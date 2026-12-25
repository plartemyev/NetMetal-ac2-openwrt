# Clean-room copper-SFP implementation (QCA8072 / NetMetal ac²)

This document records the final, hardware-validated minimal clean-room
implementation for the OptTech `OTSFP-TX` 1000BASE-T copper SFP on the
NetMetal ac² QCA8072 combo port, mapping R1–R6 of
`docs/sfp-routeros-behavior-spec.md` to the shipped changes and recording
the hardware evidence and remaining test items.

Clean-room boundary used: only the behaviour spec, the hardware spec, the
OpenWrt snapshot source tree, and the board-support patch were consulted.
No vendor binaries/source, raw reverse-engineering notes or captures were
used. The clean-room implementation session itself performed no hardware,
network, router, image build, commit or push operations; hardware RAM
validation, negative-control testing, throughput benchmarking and image
building were performed in the main integration session and are recorded
below.

## Deliverables

- `patches/openwrt-0001-ipq40xx-add-support-for-MikroTik-NetMetal-ac2.patch`
  - board-support patch, updated so `sfp` `tx-disable-gpios` uses
    `GPIO_ACTIVE_LOW` on GPIO27.
- `patches/openwrt-0002-generic-add-QCA8072-copper-SFP-support.patch`
  - git-format-patch commit adding
    `target/linux/generic/pending-6.18/716-net-phy-qca807x-support-copper-SFP-modules.patch`
    (renamed/moved from the earlier `ipq40xx/patches-6.18/713-...` carry
    during the 2026-12-25 production rebase);
  - that inner kernel patch adds only `case PHY_INTERFACE_MODE_SGMII:` to
    `qca807x_sfp_insert()` in `drivers/net/phy/qcom/qca807x.c`, plus a
    concise comment explaining the PSGMII combo/fiber fallback.
- `tmp/openwrt-snapshot/target/linux/ipq40xx/dts/qcom-ipq4019-netmetal-ac2.dts`
  - already carries `tx-disable-gpios = <&tlmm 27 GPIO_ACTIVE_LOW>;` and
    matches the updated board patch.
- `tmp/openwrt-snapshot/target/linux/generic/pending-6.18/716-net-phy-qca807x-support-copper-SFP-modules.patch`
  - synced to the new minimal inner kernel patch for main integration/build.

The inner kernel patch passes
`scripts/checkpatch.pl --strict --no-tree --no-signoff`; the outer
format-patch file triggers only the inherent embedded-diff context
false positives from `checkpatch`.

## Root cause and validated result

Two independent fixes were required and are now hardware-verified:

1. **DTS TX_DISABLE polarity (the remaining blocker):** the SFP cage
   TX_DISABLE signal on GPIO27 is physically active-low. With
   `GPIO_ACTIVE_HIGH`, Linux's SFP core state `tx_disable:0` drove GPIO27
   LOW, holding the module transmitter disabled; the module was accepted
   and `sfp1` stayed `NO-CARRIER`. Changing the DTS flag to
   `GPIO_ACTIVE_LOW` drives GPIO27 HIGH while enabled and the module links
   at 1000 Mb/s full duplex.
2. **qca807x SGMII rejection:** `sfp_select_interface()` selects
   `PHY_INTERFACE_MODE_SGMII` for 1000BASE-T SFP modules, but upstream
   `qca807x_sfp_insert()` only accepted `1000BASEX`/`100BASEX`. Adding the
   SGMII case lets the existing upstream QCA807x PSGMII combo/fiber setup
   configure the host port.

No full reg31 magic write, EEPROM classification, EEE disable/resume
sequence or custom status/LOS path is required. The upstream driver with
only the SGMII case (RMW reg31, MMD7 `0x807e` bit 0 set, original fiber
status read path) links at 1 Gbps/full and passes bidirectional traffic.

### Hardware test evidence (OpenWrt snapshot + board support)

Setup: NetMetal ac², `OTSFP-TX` in the SFP cage, Archer C7 port 1 at
`10.77.0.1`.

- Original complex qca807x patch with `tx-disable-gpios = GPIO_ACTIVE_HIGH`:
  module accepted, `sfp1` `NO-CARRIER`; `/sys/kernel/debug/gpio` showed
  GPIO27 output LOW while SFP state was `tx_disable:0`; module 88E1111
  stayed in its default state.
- Changing only the DTS flag to `GPIO_ACTIVE_LOW`: `sfp1` came up at
  1 Gbps/full (QCA8072 BMSR link, `rx_los=0`, GPIO27 output HIGH while
  enabled); double-ping over SFP passed in both directions with zero
  errors/error counters.
- Upstream qca807x + only `case PHY_INTERFACE_MODE_SGMII:` acceptance,
  with the same active-low DTS fix:
  - links at 1 Gbps/full and passes bidirectional traffic;
  - `ethtool sfp1`: `Link detected: yes`, `Speed: 1000Mb/s`,
    `Duplex: Full`, `Port: FIBRE`, link partner advertised
    `1000baseX/Full`, auto-negotiation on;
  - RX/TX counters move with zero errors.
- `ethtool -m sfp1` matches the module EEPROM; the module 88E1111 remains
  at its default `reg27 = 0x829c`.
- Forced Archer WAN PHY to 100BASE-TX full only: ping over SFP still
  passes after ~2 s of host link down/up; host `sfp1` stays linked and
  reported 1 Gbps/full; restoring Archer to 1000 auto restores ping. The
  module handles copper-side negotiation itself; RouterOS's reported
  1 Gbps is not contradicted.
- `ip link set sfp1 down` drives GPIO27 LOW and link down; `up` drives it
  HIGH, restores 1 Gbps link and ping passes.
- Manual PHY4 reg31 writes: writing `0x0503` reads back `0x0533` while link
  down and `0x0513` while linked; writing `0x8500` reads back `0x8500`.
  Bits 4/5 are hardware readback/status bits, not simply lost write bits;
  upstream RMW and full-write magic are unnecessary.
- The minimal driver patch sets MMD7 `0x807e` bit 0 (normal upstream
  behavior) and still works; no custom EEPROM classification, EEE disable,
  resume/wake sequence or custom status path is required for this copper
  module.
- Final clean rebuild from the trimmed patches: initramfs 8,042,748 bytes,
  SHA-256 `994d21296fbb44a8b7439350b6a059d9f26475ffc369f0fc764d289204ce6bda`;
  RAM boot re-confirmed `sfp1` 1 Gbps/full, `rx_los=0`, GPIO27 high, and
  bidirectional ping over the SFP cage before returning RouterOS.
- Negative control with active-low DTS and **unmodified upstream `qca807x`
  (no 713 SGMII patch)**: module rejected (`Incompatible SFP module
  inserted`), SFP state `Module state: error`, `Main state: down`,
  `tx_disable: 1`, GPIO27 low, `sfp1` `NO-CARRIER`, PHY4 `reg31=0x8500`,
  module `reg27=0x829c`, ping fails. Confirms both the DTS polarity fix and
  the SGMII acceptance change are required.
- Throughput under the minimal clean-build image (10 s tests; C7 switch
  port 1 and OpenWrt `sfp1` hardware counters verified payload traversal):
  - OpenWrt L2 bridge path with Archer C7 CPU as `iperf3` endpoint
    (`br-lan arp_ignore=1` so C7 WAN IP is only reachable through the SFP
    path): devVM→C7 290 Mbit/s sender / 288 Mbit/s receiver; C7→devVM
    248 Mbit/s. C7 MIPS CPU-limited (matches earlier ~213–294 Mbit/s C7
    baseline), but confirms the path.
  - Archer C7 switch hairpin (port 1 joined VLAN1) + OpenWrt `br-lan`
    endpoint on 10.77.0.2 (ether1 detached, single bridge; static ARM TCP
    throughput tool `tput`): single-stream push devVM→OpenWrt
    756.9 Mbit/s, pull OpenWrt→devVM 935.2 Mbit/s; 4-stream aggregate
    918.5 Mbit/s push and 919.5 Mbit/s pull; zero FCS/align/RX/TX error
    counters.
  - Note: creating a temporary second bridge (`br-sfp`) around `sfp1`
    triggered a qca8k/DSA unicast-forwarding loss requiring a power cycle;
    keep the single-bridge layout for ramps/tests.

## Requirement mapping

### R1 — Port/PHY topology and bindings (implemented in board patch)

- Board DTS topology remains as in the clean-room board patch: QCA8072
  package on PSGMII, `ether1` = PHY3/switch port 4, `sfp1` = PHY4/switch
  port 5, `sfp = <&sfp>` on `ethphy4`, I2C GPIO SDA35/SCL34, module-detect
  GPIO24 active-low, LOS GPIO25 active-high, no tx-fault.
- **Changed:** `tx-disable-gpios = <&tlmm 27 GPIO_ACTIVE_LOW>` in the board
  patch (and matching snapshot DTS), proven by the hardware test above.
- Board image packages already include `kmod-i2c-gpio` and `kmod-sfp`.
- `CONFIG_MARVELL_PHY` remains disabled; the module 88E1111 is not bound or
  configured and stays at default `reg27 = 0x829c`, which is sufficient.

### R2 — Host-side mode selection (minimal kernel patch)

- `qca807x_sfp_insert()` accepts `PHY_INTERFACE_MODE_SGMII` alongside
  `1000BASEX`/`100BASEX`. It logs the selected mode and uses the existing
  upstream path:
  - sets PHY4 chip configuration to PSGMII combo/fiber mode (RMW mode
    bits), enables MMD7 `0x807e` bit 0, selects the fiber page, and sets
    `PORT_FIBRE`.
- Hardware-verified: SGMII-selected `OTSFP-TX` is accepted, links at
  1 Gbps/full and passes traffic.
- Superseded spec suggestions (not needed on this hardware): full-write
  PHY4 reg31 `0x0503`, RouterOS EEPROM `SP7041-E`/100BASE-FX
  classification, and leaving MMD7 `0x807e` bit 0 clear. The minimal patch
  keeps upstream RMW and `0x807e` behavior; manual register readbacks
  explain the `0x0533`/`0x0513` values.
- Fiber 1000BASE-X support is preserved unchanged by keeping the existing
  `1000BASEX`/`100BASEX` cases and fiber status path.

### R3 — QCA8072 package/SerDes initialization (no new change)

- Existing in-tree `qca8k-ipq4019` PSGMII initialization/calibration and
  `qca807x` package init are unchanged. With them, the minimal host patch
  plus DTS polarity fix produces a working 1 Gbps link and traffic on this
  board.
- RouterOS-specific QCOM-branch packet-calibration/MMIO differences remain
  deferred; no speculative package/PSGMII patch was added. If a future
  hardware issue appears, the spec's staged bisection plan remains the
  reference: PSGMII MMIO `0x98000+0x1b4/0x288`, SoC `0x1812008`, MMD7
  `0x8028` low bits, PHY0..2 self-test, `0x8076`, and PHY5 `reg0x0b`.

### R4 — Port enable/disable and EEE

- No custom driver enable/disable/EEE code is needed. Upstream qca807x
  power-down/power-up and phylib port start/stop are sufficient.
- Hardware-verified: `sfp1` down drives GPIO27 LOW and brings link down;
  up drives GPIO27 HIGH and restores 1 Gbps link and ping.
- TX_DISABLE polarity is fixed in DTS (`GPIO_ACTIVE_LOW`). RouterOS EEE
  disable writes and custom reset/wake sequence are not required for this
  module.

### R5 — EEPROM/status/link handling

- SFP core handles EEPROM reads/checksums, module presence, LOS state and
  SFP GPIO polling using the existing DTS bindings.
- Hardware-verified: `ethtool -m sfp1` matches the EEPROM; module 88E1111
  remains unbound/default; `ethtool sfp1` reports link/1000/full/FIBRE and
  1000baseX/Full partner advertisement with auto-negotiation on; `rx_los=0`;
  traffic counters move with zero errors.
- The module handles its own copper-side negotiation: with Archer forced to
  100BASE-TX full, traffic still passes after a brief host link bounce while
  the host reports 1 Gbps/full (matching RouterOS's software-reported
  status).
- No custom RouterOS-style EEPROM cache, `SP7041-E` classification, forced
  speed override or LOS gating is needed for the tested copper module.

### R6 — Polling/link propagation

- Existing Linux phylib polling, SFP core delayed-work GPIO polling and
  DSA/phylink switch-port link propagation are sufficient; verified by link
  up/down/up and traffic tests. No SFP interrupt handler was added.

## Hardware-verified vs deferred

**Hardware-verified on NetMetal ac² with OTSFP-TX:**

- TX_DISABLE active-low DTS polarity (GPIO27 drive and link behavior).
- `case PHY_INTERFACE_MODE_SGMII:` acceptance in `qca807x_sfp_insert()`.
- 1 Gbps/full link, bidirectional ping, moving RX/TX counters, zero errors.
- `ethtool -m` EEPROM match and unbound 88E1111 default `reg27 = 0x829c`.
- Partner forced to 100BASE-TX full: traffic passes, host reports
  1 Gbps/full.
- Port down/up carrier and GPIO27 enabling/disabling.
- Manual PHY4 reg31 readback behavior (`0x0533` down, `0x0513` linked,
  `0x8500` write-back).
- Upstream MMD7 `0x807e` bit 0 set is compatible with this copper module.
- Negative control without the SGMII acceptance patch (active-low DTS only)
  rejects the module and stays link-down.
- Throughput via OpenWrt SFP path: single-stream 756.9/935.2 Mbit/s
  (push/pull, C7 switch hairpin + OpenWrt endpoint) and 4-stream aggregate
  ~919 Mbit/s both directions; iperf3 via C7 CPU endpoint 290/248 Mbit/s
  (C7 CPU-limited); counters confirm SFP traversal.
- Physical hotplug (2026-12-24, multiple remove/reinsert cycles): carrier
  down with `rx_los=1`, module remove/reinsert and EEPROM re-read logged on
  each insertion, SGMII acceptance on each insert, final link restored at
  1 Gbps/full with `moddef0=1`, `rx_los=0`, clean ping to the SFP partner,
  moving counters and zero errors.

**Still deferred / remaining test plan:**

1. **1000BASE-X fiber module + optical loopback:** validate the preserved
   `1000BASEX` path, MMD7 `0x807e` behavior, link/status and traffic.
2. **EEPROM/DDMI edge cases:** `ethtool -m` matches and EEPROM re-read during
   physical hotplug is verified; optionally test A2/DDMI and other modules.
   OTSFP-TX has no A2 read (`[0x5c]=0`).
3. **LOS assertion:** `rx_los=1` was observed during removal/link-down and
   cleared on link-up during hotplug monitoring; direct optical LOS
   injection remains optional.
4. **Marvell 88E1111 binding:** optional only; currently unbound/default is
   validated. Do not enable/bind without confirming interface-mode
   compatibility with the QCA host mode.
5. **Deep 100 Mbit/s host-rate question:** forced 100BASE-TX partner traffic
   works and host reports 1 Gbps/full; if needed, capture QCA PHY4 media
   status/module pages to confirm the host SerDes rate mechanism.
6. **RouterOS QCOM/package calibration deltas:** deferred and not required
   for successful copper operation with the in-tree init; revisit only if
   future hardware shows a link issue.
7. **TX_DISABLE electrical measurement:** functional polarity is verified
   through GPIO state and link behavior; optional scope measurement remains.

## Build/integration notes

- Upstreaming, OpenWrt board-PR separation and local-carry strategy are
  tracked in `PLAN.md` section 15 (Linux netdev submission first, board PR
  independent, generic pending/backport patch for OpenWrt if needed, no
  standalone kmod package for the built-in driver).
- The outer patch `openwrt-0002-generic-...` adds the inner kernel patch
  under `target/linux/generic/pending-6.18/` (finalized on the 2026-12-25
  rebase; generic pending patch `716-net-phy-qca807x-support-copper-SFP-modules.patch`)
  and applies cleanly to the clean latest snapshot plus updated
  board-support patch.
- The production patch set (including this SGMII carry) was rebuilt and
  RAM-validated on OpenWrt master `b2814cd0330c` on 2026-12-25; see
  `docs/production-image-validation.md`. Note: an incremental build with a
  stale kernel build directory left over from the negative-control test
  silently kept an unpatched `qca807x.c`; force a clean kernel
  prepare/rebuild before final images and PR evidence.
- The inner kernel patch passes
  `scripts/checkpatch.pl --strict --no-tree --no-signoff`; the outer
  format-patch file only shows the inherent embedded-diff context false
  positives.
