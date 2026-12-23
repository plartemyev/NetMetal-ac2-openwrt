# Clean-room copper-SFP implementation (QCA8072 / NetMetal ac²)

This document maps the behavioural requirements R1–R6 of
`docs/sfp-routeros-behavior-spec.md` to the clean-room changes produced for
the OptTech `OTSFP-TX` 1000BASE-T copper SFP on the NetMetal ac² QCA8072
combo port. It also records deliberate deferrals and the staged hardware
test plan.

Clean-room boundary used for this work: only the behaviour spec, the
hardware spec, the OpenWrt snapshot source tree, and the existing board
patch were consulted. No vendor binaries/source, raw reverse-engineering
notes, prior test-only patch, or test captures were used. No hardware,
network, router or build image was touched.

## Deliverable patch

`patches/openwrt-0002-ipq40xx-add-QCA8072-copper-SFP-support.patch`

This git-format-patch style commit adds one OpenWrt kernel patch to the
snapshot:

- `target/linux/ipq40xx/patches-6.18/713-net-phy-qca807x-support-copper-SFP-modules.patch`

The inner kernel patch modifies only `drivers/net/phy/qcom/qca807x.c` and
compiles cleanly with the target arm toolchain flags (`-Werror`) when
applied to the in-tree 6.18.68 source. Both the inner kernel patch and the
outer OpenWrt patch pass:

```
scripts/checkpatch.pl --strict --no-tree --no-signoff <patch>
```

No package/PSGMII patch is included; the evaluation and reasoning are in
the R3 section below. The remaining R3 differences are left as explicit
hardware-test candidates rather than unconditional generic-driver writes.

## Requirement mapping

### R1 — Port/PHY topology and bindings (covered by existing board patch)

The existing board-support patch already provides the topology required by
R1 and is not changed here:

- `target/linux/ipq40xx/dts/qcom-ipq4019-netmetal-ac2.dts`
  - QCA8072 package `ethernet-phy-package@0` with
    `qcom,qca8072-package` and `qcom,package-mode = "psgmii"`.
  - `ethphy0..2` disabled; `ethphy3` -> `ether1` (`swport4`), `ethphy4` ->
    `sfp1` (`swport5`), `sfp = <&sfp>` on `ethphy4`.
  - `sfp` node has `tx-disable-gpios` GPIO27 active high, `mod-def0-gpios`
    GPIO24 active low, `los-gpios` GPIO25 active high, no tx-fault, and
    `i2c-bus = <&sfp_i2c>`.
  - `i2c-gpio` uses SDA GPIO35 / SCL GPIO34 open-drain.
- `target/linux/ipq40xx/image/mikrotik.mk` already includes
  `kmod-i2c-gpio` and `kmod-sfp`.
- `CONFIG_MARVELL_PHY` remains disabled in the ipq40xx config, so the
  module's unbound 88E1111 is not configured or switched to SGMII. The
  driver changes do not require the module PHY to be bound or accessed for
  basic copper operation.

TX_DISABLE physical polarity remains open per the spec: RouterOS drives its
raw value 1 while enabled, while the DTS uses active high. No polarity
change was made without a hardware measurement; see the test plan.

### R2 — Host-side mode selection (implemented in `qca807x.c`)

Implemented in the kernel patch:

- `qca807x_sfp_insert()` now accepts `PHY_INTERFACE_MODE_SGMII` (selected
  by `sfp_select_interface()` for 1000BASE-T SFP link modes) in addition to
  `1000BASEX` and `100BASEX`. The previous "Incompatible SFP module" path
  no longer rejects the copper module.
- Generic 1000BASE-T EEPROM classification follows the spec:
  - `qca807x_sfp_is_1000base_t()` implements
    `r = (EEPROM[6] & 0x08) && PN != "SP7041-E"` using
    `id->base.e1000_base_t` and `strncmp(id->base.vendor_pn, "SP7041-E", 8)`.
  - `qca807x_sfp_has_100base_fx_hint()` implements
    `fx = (EEPROM[6] & 0x10) || EEPROM[0x0c] == 1` using
    `id->base.e100_base_lx || id->base.br_nominal == 1`.
  - The insert log now records the classification:
    `<mode> SFP module inserted (sgmii:<r>, 100base-fx:<fx>)`.
    For `OTSFP-TX` (`r=1`, `fx=0`) this reports `sgmii:1, 100base-fx:0`.
- PHY4 `reg 0x1f` is now a full write instead of RMW preserving strap bits:
  - `QCA807X_CHIP_CONFIGURATION_SFP_MODE` = mode 3 (PSGMII combo/fiber) |
    `BIT(8)` | `BIT(10)` = `0x0503` (bit 15 clear, bits 4/5 cleared).
  - `QCA807X_CHIP_CONFIGURATION_SFP_100FX_MODE` = mode 3 | `BIT(10)` =
    `0x0403` (bit 8 clear) only when `r == 0 && fx`.
  - The same exact value (`priv->sfp_cfg`) is full-written on SFP port
    enable in `qca807x_resume()`.
- MMD7 `0x807e` bit 0:
  - It is **not** set for SGMII-selected copper 1000BASE-T modules, matching
    RouterOS's complete absence of `0x807e` writes.
  - It is retained only for Base-X (`1000BASEX`/`100BASEX`) modules with an
    explicit code comment. This is a deliberate difference from RouterOS to
    preserve existing upstream fiber auto-detection until fiber hardware
    validation is done.
- No unused `phy_helper` SFP-FSM high-speed/name quirk tables were added.
- Insertion also follows the RouterOS AN-restart rule: if BMCR AN enable
  (`BMCR_ANENABLE`, bit 12) is set, `BMCR_ANENABLE | BMCR_ANRESTART`
  (`0x1200`) is ORed into BMCR.
- `qca807x_sfp_remove()` clears the classification state, selects the
  copper page, and restores `PORT_TP`.

### R3 — QCA8072 package/SerDes initialization (evaluated; no new patch)

Existing in-tree code already covers substantial parts of R3:

- `drivers/net/dsa/qca/qca8k-ipq4019.c:psgmii_vco_calibrate()` implements:
  - PHY5 `reg0` pulse `0x5b -> 0x1b -> 0x5b`;
  - poll MMD1 `0x28` bit 0;
  - 50 ms delay;
  - PHY5 `reg0x1a = 0x2230`;
  - PSGMII `0x9c` bit 14 VCO-calibration restart;
  - poll PSGMII `0xa0` bit 0;
  - 50 ms delay;
  - PHY5 `reg0x1a = 0x3230`;
  - PHY5 `reg0 = 0x5f`;
  - 200 ms delay.
- `ipq4019_psgmii_configure()` already performs the PSGMII MMIO writes:
  - `0x98000 + 0x1b4`: clears `BIT(0)` (RouterOS full-writes `0x2200` on
    d23-dk; this RMW is equivalent only if the other strap bits are
    already `0x2200` — **open**);
  - `0x98000 + 0x288`: writes `0x8380`, exactly the d23-dk RouterOS value
    (the `0x8580` value is for other boards and is not overridden).
- `qca8k_do_dsa_sw_ports_self_test()`,
  `qca8k_test_dsa_port_for_errors()` and `qca8k_phy_pkt_gen_prep()` already
  run a per-port packet-loopback self-test with up to
  `QCA8K_PSGMII_CALB_NUM` (100) calibration retries, using MMD7 `0x8028`
  bit 15 broadcast write enable, `0x8029` (0 then 3),
  `0x8021` (4096 packets), `0x8062` (1504 bytes), `0x8020` (`0xa000`),
  and `0x802d/e/f` error counters. Differences from the RouterOS QCOM
  sequence remain:
  - Linux calibrates only available DSA ports with `phy-handle` (ports 4
    and 5 here), not PHY addresses 0..4;
  - Linux modifies only bit 15 of `0x8028`, while RouterOS writes
    `0x801f -> 0x001f` (low 5 bits semantics are **open**);
  - Linux does not write LED register `0x8076 = 0x0670` (spec identifies
    this as LED setup, not a calibration result);
  - Linux does not do the board/revision-specific debug, reg `0x14`
    bit 5 / BMCR bit 15, or PHY31 global setup writes;
  - Linux uses PSGMII `0x9c` bit 14 instead of toggling SoC
    `0x1812008` bit 0 (`GCC_ESS_BCR` bit 0) with the 200 ms sleep.
- `drivers/net/phy/qcom/qca807x.c:qca807x_phy_package_config_init_once()`
  already performs package mode setup, PHY5 reset toggle, analog reset,
  AZ workaround (`MMD1 0x6d`), TX-drive strength write, and PSGMII self-test
  hibernate bit clear (`MMD3 0x805a` bit 1). The inherited
  `qcom,tx-drive-strength-milliwatt = <300>` writes PHY5 `reg0x0b = 0x008a`;
  RouterOS does not write `reg0x0b` on d23-dk, and the RouterOS power-on
  value is **open**.

Because most R3 behaviour is already present in-tree and the remaining
deltas are either already implemented in an alternative form or are
unproven/board-specific, no optional staged R3 patch was added. Candidate
follow-up changes (only after hardware proves them necessary) are listed in
the test plan: DT-gated full write of PSGMII `0x1b4 = 0x2200`, SoC
`0x1812008` bit 0 toggle, `0x8028` low bits, PHY0..2 self-test coverage,
`0x8076 = 0x0670`, and PHY5 `reg0x0b` handling. This avoids silently
adding speculative hardware magic as unconditional generic-driver
behaviour.

### R4 — Port enable/disable, wake/reset and EEE (implemented in `qca807x.c`)

Implemented in the kernel patch:

- `qca807x_disable_eee()` writes:
  - MMD3 (`MDIO_MMD_PCS`) `0x805d = 0x1000`;
  - MMD7 (`MDIO_MMD_AN`) `MDIO_AN_EEE_ADV` (`0x003c`) = `0x0000`.
- `qca807x_probe()` calls `phy_disable_eee()` so phylib does not
  re-advertise EEE on this board/MAC path; the explicit MMD writes are done
  in `qca807x_config_init()`, `qca807x_config_aneg()` and
  `qca807x_resume()`.
- SFP port enable (`qca807x_resume()`, called on `phy_start()` /
  port-up):
  - if `phydev->sfp_bus` is present, full-writes PHY4 `reg 0x1f` with
    `priv->sfp_cfg` (`0x0503` or `0x0403`);
  - wakes/resets PHY via BMCR: clears `BMCR_PDOWN` (bit 11), sets
    `BMCR_RESET` (bit 15), polls until reset clears;
  - writes BMCR `0x1200` (`BMCR_ANENABLE | BMCR_ANRESTART`);
  - disables EEE.
- Port disable (`qca807x_suspend()`) full-writes BMCR `BMCR_PDOWN`
  (`0x0800`).
- `qca807x_sfp_insert()` also restarts AN (`BMCR |= 0x1200`) on insertion
  when BMCR AN enable is set, as required by R2/R5.
- Cached EEPROM-valid clearing on disable is not replicated as a fake
  driver cache: Linux SFP core owns EEPROM/module state and re-reads on
  insertion. See R5/deferrals.

### R5 — EEPROM/status/link handling (implemented in `qca807x.c`)

- SFP A0/A2 EEPROM reads, checksum checks, module presence polling, and
  TX enable/disable are handled by the in-tree Linux SFP core
  (`drivers/net/phy/sfp.c`, `sfp-bus.c`), driven by the existing DTS.
- Insertion classification, logging, PHY4 mode write and AN restart are in
  `qca807x_sfp_insert()` as described under R2.
- Link reporting for SGMII-selected 1000BASE-T copper modules is handled by
  `qca807x_read_sgmii_status()`:
  - double-reads BMSR and uses `BMSR_LSTATUS` (bit 2), like RouterOS's
    QCA8072 BMSR-derived link;
  - gates link with SFP core link/LOS state tracked by
    `qca807x_sfp_link_up()` / `qca807x_sfp_link_down()` (which trigger the
    PHY state machine when started);
  - reports `SPEED_1000` / `DUPLEX_FULL` for a generic 1000BASE-T module, or
    `SPEED_100` / `DUPLEX_FULL` for the EEPROM 100BASE-FX hint, regardless
    of the module copper-side negotiated speed;
  - reports unknown speed/duplex while down.
- `qca807x_read_status()` dispatches to this function only for
  `PORT_FIBRE` when `priv->sfp_sgmii`; Base-X fiber keeps the existing
  `qca807x_read_fiber_status()` path, and copper/removed keeps
  `at803x_read_status()`.
- The module's IEEE `los-gpios` handling is delegated to SFP core, which
  asserts/deasserts `link_up`/`link_down` according to the module EEPROM LOS
  options. Module absence forces carrier down (allowed by R5's "optionally
  force down if absent"); module presence remains a separate SFP core
  status flag.
- Deliberate differences remaining:
  - Linux SFP core still probes the module PHY over MDIO-over-I2C
    (`0x56`) because the EEPROM advertises 1000BASE-T; with
    `CONFIG_MARVELL_PHY` disabled it remains unbound and unconfigured.
    Basic copper operation does not depend on it. SFP core also re-reads
    EEPROM on insertion rather than reproducing RouterOS's cached-image
    remove+reinsert quirk.
  - The `phy+0xc8` bit 4 condition and direct GPIO24/25 polling in RouterOS
    are represented through SFP core's standard GPIO state machine instead.

### R6 — Polling/link propagation (covered by existing Linux stack)

- Linux phylib polls the PHY state machine (no PHY IRQ on this path); the
  SFP core polls `mod-def0`/LOS through its delayed work; DSA/phylink
  propagates PHY link/speed/duplex changes to the QCA8337 switch MAC port
  status register via `qca8k_phylink_ipq4019_mac_link_up()/down()`.
- The new SFP link callbacks call `phy_trigger_machine()` when the PHY is
  already started, so LOS/module link transitions are propagated promptly.
- No SFP interrupt handler was added. Linux polling cadence differs from
  RouterOS's 10-jiffy timer; exact period was not a functional requirement.

## Deliberate deferrals / open items

1. RouterOS `qcom,ipq4019` branch execution and need for its PSGMII
   package-calibration sequence (R3 open item): in-tree qca8k-ipq4019
   calibration remains enabled; no new package patch was added.
2. PSGMII MMIO `0x1b4` full value `0x2200` vs in-tree clear-bit-0 RMW;
   `0x288 = 0x8380` already matches d23-dk.
3. SoC `0x1812008` bit 0 toggle vs in-tree PSGMII `0x9c` bit 14 restart.
4. MMD7 `0x8028` low bits `0x1f`, PHY0..2 packet self-test coverage,
   `0x8076 = 0x0670`, board/debug/reg `0x14`/BMCR bit 15 tuning.
5. PHY5 `reg0x0b`: inherited DT `<300>` -> `0x008a` vs RouterOS no write /
   unknown default.
6. PHY4 `reg 0x1f` reset-time `0x8500` full write vs in-tree config-init
   RMW and `SFP_MODE` full write on enable/insertion.
7. MMD7 `0x807e` bit 0: kept for Base-X fiber only; copper does not set
   it. Fiber hardware validation must confirm whether Base-X needs it or
   can also stay clear like RouterOS.
8. TX_DISABLE polarity (DTS active high vs RouterOS raw 1 while enabled).
9. Module 88E1111 left unbound (`CONFIG_MARVELL_PHY` disabled) and SFP core
   MDIO-over-I2C probe retained; do not enable/bind Marvell PHY without
   confirming its interface mode matches the QCA host mode.
10. 100 Mbit/s copper host-rate mechanism and RouterOS `phy+0xc8` flag
    remain open hardware questions.

## Staged hardware test plan

Every register/PHY experiment should use a dead-man reboot (hardware
watchdog or scheduled watchdog as required by the spec) and should not
clear PHY5 `reg0` bit 6 without recovery armed.

### Stage 0 — build and boot minimal patch only

1. Apply `patches/openwrt-0002-ipq40xx-add-QCA8072-copper-SFP-support.patch`
   to the clean snapshot + board-support patch. Ensure the target kernel
   build directory is refreshed from pristine source so
   `713-net-phy-qca807x-support-copper-SFP-modules.patch` is applied.
2. Build an initramfs image containing the existing `kmod-i2c-gpio` and
   `kmod-sfp` packages (no full image build is performed in this workspace).
3. Netboot with dead-man recovery and the `OTSFP-TX` module inserted.

### Stage 1 — verify host-side patch (R2/R4/R5/R6)

1. Boot/insert logs:
   - expect `SGMII SFP module inserted (sgmii:1, 100base-fx:0)` for the
     OTSFP-TX;
   - expect no `Incompatible SFP module inserted`;
   - check `/sys/kernel/debug/sfp/state` and SFP netlink/ethtool module
     information for presence, LOS, tx-disable and module EEPROM.
2. Read QCA8072 PHY4 (MDIO 4) registers after port up/insert:
   - reg `0x1f` = `0x0503` (mode 3, fiber page, bit 15 clear, bits 4/5
     clear, bits 8/10 set);
   - reg `0` BMCR has AN enabled/restarted (`0x1200` after enable/insertion);
   - reg `1` BMSR link bit 2, reg `0x1a` media detect, reg `0x11` status;
   - MMD3 `0x805d = 0x1000`; MMD7 `0x003c = 0`; MMD7 `0x807e` bit 0 clear
     for the copper module.
3. Check package/PSGMII state read-only:
   - PHY5 `reg0 = 0x005f`, `reg0x1a`, `reg0x0b` (record actual value and
     compare with inherited `0x008a`);
   - PSGMII MMIO `0x98000 + 0x1b4` and `+ 0x288` (expect `0x2200` if the
     driver RMW matches, and `0x8380`).
4. Link/traffic check:
   - `sfp1` carrier up; `ethtool` reports speed 1000/full (not module
     copper speed);
   - ping/ARP/L2 traffic through `sfp1` to a 1 Gbps partner;
   - repeat with partner forced to 100 Mbit/s full: verify traffic passes
     while OpenWrt reports 1000/full (matching RouterOS's forced status),
     and record QCA PHY4 BMSR/media-detect and module copper/fiber page
     registers for the spec open question.
5. Hotplug/removal and down/up:
   - remove/reinsert module: carrier drops/returns, no stale link;
   - `ip link set sfp1 down/up`: PHY4 BMCR powers down/up as expected,
     reg `0x1f` remains `0x0503` and carrier recovers.
6. LOS/polarity:
   - verify `los-gpios` state and carrier gating when LOS is asserted (if
     the module EEPROM declares LOS support);
   - measure GPIO27 raw/electrical level in enabled/disabled states and
     test DTS active-high vs active-low if link/presence behaves wrongly.

### Stage 2 — host-side bisection if Stage 1 does not link

Without touching PHY5, compare the RouterOS-observed host differences in
small steps (test-only writes, one at a time):

1. PHY4 reg `0x1f`: compare `0x0503` with strap-preserving `0x0533` and
   with `0x0403`.
2. MMD7 `0x807e` bit 0: test setting bit 0 for the copper module even
   though RouterOS leaves it clear.
3. BMCR `0x1200` restart/wake sequence and EEE disable writes
   (`0x805d = 0x1000`, MMD7 `0x003c = 0`).
4. Read PHY4 `reg 1`, `reg 0x1a`, `reg 0x11`, module 88E1111 copper and
   fiber-page registers after each step; confirm partner link state.

### Stage 3 — package/PSGMII bisection (only if Stage 2 insufficient)

1. Compare current in-tree qca8k calibration registers with the spec's
   RouterOS QCOM sequence; specifically read PSGMII `0x1b4`/`0x288`,
   PHY5 `reg0`/`reg0x1a`/`reg0x0b`, MMD7 `0x8028`/`0x8029`/`0x8021`/
   `0x8062`/`0x8020`/`0x802d/e/f`, and SoC `0x1812008`.
2. If needed, test candidate patches separately (DT-gated, not
   unconditional generic behaviour): PSGMII `0x1b4 = 0x2200`, SoC
   `0x1812008` bit 0 toggle with 200 ms sleep, `0x8028` low bits
   `0x801f/0x001f`, PHY0..2 self-test coverage, `0x8076 = 0x0670`, and
   PHY5 `reg0x0b` behaviour.
3. Do not add the RouterOS clear-bits-`f0` PHY5 `reg0x0b` branch on d23-dk;
   RouterOS skips that branch for this board.

### Stage 4 — fiber and module-PHY validation

1. With a known 1000BASE-X fiber SFP and optical loopback, verify:
   - `qca807x_sfp_insert()` accepts it and still sets the fiber auto-detect
     bit (current explicit difference from RouterOS);
   - PHY4 reg `0x1f = 0x0503`, link/status and traffic work.
   If fiber works without `0x807e` bit 0, a follow-up patch can drop the
   conditional write to match RouterOS fully.
2. Test `CONFIG_MARVELL_PHY` disabled/unbound first (default); only
   separately test binding the 88E1111 after checking its page 0,
   register 27 (`0x1b`) and ensuring its interface mode matches the QCA
   host mode (do not silently force SGMII while QCA remains Base-X).
3. Re-check 100 Mbit/s copper operation and the host-rate mechanism per
   spec section 6.2 item 4.

## Build/integration notes

- The outer patch adds a kernel patch file; after applying it, refresh the
  target kernel source tree before building if a prior `build_dir` already
  contains manually modified kernel sources. The snapshot's current
  `build_dir` is ignored by git and must not be treated as a clean source
  base.
- The inner patch is applied by OpenWrt's normal target patch application
  (`target/linux/ipq40xx/patches-6.18/`), after the existing board-support
  changes. No full image build was performed here.
- Syntax/compile verification performed here: the modified `qca807x.c`
  compiled successfully to an ARM object with the target toolchain's
  `-Werror` build command; both inner and outer patches passed OpenWrt
  `checkpatch.pl --strict --no-tree --no-signoff`.
