# SFP copper-module bring-up research (OpenWrt)

> **Status (2026-12-24, later hardware validation):** copper bring-up is
> resolved — the earlier no-link was caused by active-high `tx-disable-gpios`
> holding the module transmitter disabled, plus `qca807x_sfp_insert()`
> rejecting the SGMII-selected 1000BASE-T module. With `GPIO_ACTIVE_LOW` and a
> one-case SGMII acceptance patch the stock driver links at 1 Gbps/full and
> passes traffic; see the clean-room section below and
> `docs/sfp-cleanroom-implementation.md` for the final validation and
> throughput results. The sections below retain the earlier investigation
> history.

Early hardware RAM-boot test completed 2026-12-24. The simple `qca807x`
SGMII-selected-copper-module fallback accepts the module and configures the
combo PHY for fiber, but did **not** establish a link at that stage. The
earlier assumption that this module can only operate at 1000 Mbit/s on this
host path is also not confirmed: under RouterOS the same module linked and
passed ARP with the Archer WAN port forced to 100 Mbit/s. Baseline RouterOS
behaviour is in `docs/sfp-routeros-diagnostics.md`.

## Problem

The inserted **OptTech OTSFP-TX** copper SFP identifies as 1000BASE-T in its
SFF-8472 base EEPROM (transceiver code `e1000_base_t`, 8B/10B encoding, RJ45).
Its on-module Marvell 88E1111 PHY is visible over SFP MDIO-over-I2C
(`i2c:sfp:16`, MDIO address `0x16`) with PHY ID `0x01410cc2`.

Linux therefore parses `1000baseT_Half/Full` and `sfp_select_interface()`
returns `PHY_INTERFACE_MODE_SGMII` (it checks 1000BASE-T before 1000BASE-X).
In-tree `qca807x_sfp_insert()` only accepts `1000BASEX` and `100BASEX`; it logs:

```text
sfp sfp: module OptTech          OTSFP-TX         rev F    sn ... dc 250326
Qualcomm QCA8072 90000.mdio-1:04: sgmii SFP module inserted
Qualcomm QCA8072 90000.mdio-1:04: Incompatible SFP module inserted
```

The `-EINVAL` moves the SFP core into `Module state: error` and leaves
`tx_disable: 1`; the PHY never gets configured for the cage.

## Hardware constraint on QCA8072

- QCA8072/8075 has only three package modes (upstream driver/binding and
  QCA8075 datasheet block diagram):
  1. PSGMII, 5 copper ports.
  2. PSGMII, 4 copper ports + 1 combo port (SerDes is 1000BASE-X / 100BASE-FX).
  3. QSGMII for ports 0-3 + SGMII for copper port 4.
- Option 3's SGMII path is a MAC-side/copper-port mode, not an SFP combo
  SerDes mode. It also requires QSGMII, while the IPQ4019 ESS and
  `qca8k-ipq4019` use PSGMII (`TCSR_ESS_PSGMII`), so option 3 is not usable
  on this board without breaking the switch link.
- The OTSFP-TX datasheet states that 10/100/1000BASE-T operation requires a
  host SGMII interface, and that with a SerDes that does not support SGMII the
  module operates at **1000BASE-T only**. However, the RouterOS 100 Mbit/s
  test below shows traffic passing with a 100 Mbit/s copper link, so the
  module/host interaction is not yet fully understood and a pure 1000BASE-X
  model must not be assumed without qualification.
- Upstream discussion of QCA807x notes that some 1000BASE-T SFPs power up in
  1000BASE-X mode (as this 88E1111 does: register 27 `0x829c`, mode `0xc`,
  legacy GBIC 1000BASE-X without 1000BASE-X autonegotiation) and are normally
  switched to SGMII by the 88E1111 PHY driver in Linux; other modules rely on
  SGMII. On QCA8072 option 2, SGMII was reported to work poorly (half duplex /
  dropped packets) and is not the advertised fiber path.

## RouterOS 100 Mbit/s link test

On 2026-12-23/24, with RouterOS 7.25.2 and the SFP connected to Archer C7 WAN
port 1 (`eth0.2`, `10.77.0.1/24`):

- Setting RouterOS `sfp1 advertise=100M-baseT-full` alone did not change the
  link.
- Forcing the Archer C7 WAN internal PHY (PHY0) to advertise 100BASE-TX only
  via its MDIO helper:
  - `/tmp/mii eth0 0 4 0x0101`
  - `/tmp/mii eth0 0 9 0x0000`
  - `/tmp/mii eth0 0 0 0x1200`
  made Archer port 1 link at `100baseT full-duplex auto`.
- `tcpdump` on Archer `eth0.2` captured bidirectional ARP over the SFP:
  requests from NetMetal `sfp1` MAC `dc:2c:6e:3f:08:6a` to `10.77.0.1` and
  replies from Archer WAN MAC `b0:be:76:6b:74:f4` to the NetMetal `sfp1` MAC.
  RouterOS ping got no ICMP reply, probably because of the Archer WAN firewall,
  but the ARP exchange proves L2 traffic passed at 100 Mbit/s.
- RouterOS `/interface ethernet monitor sfp1 once` continued to report
  `rate: 1Gbps` and stale partner advertising throughout. Treat those RouterOS
  SFP monitor speed fields as unreliable for this copper module; the Archer
  port link state and packet capture are authoritative.
- Archer PHY0 was restored (`reg4=0x0de1`, `reg9=0x0200`, reset `reg0=0x1200`);
  Archer port 1 returned to `1000baseT full-duplex auto`.

This result invalidates the earlier assumption that the module is restricted to
1 Gbit/s on this host path. It could indicate RouterOS drives the combo SerDes
in SGMII mode for copper modules, or that the module/host path handles 100M
differently than the simple 1000BASE-X fallback model predicts. This needs to
be resolved before choosing the final OpenWrt fix.

## Upstream status

As of 2026-12-24, Linux `master` (which includes the January 2026 `phy_port`
series by Maxime Chevallier) converts `qca807x` to the generic phylib SFP
handling but still registers only `PHY_INTERFACE_MODE_1000BASEX` and
`PHY_INTERFACE_MODE_100BASEX` for the combo port. OpenWrt snapshot is on
Linux 6.18.68 with the older `qca807x_sfp_insert()`/`sfp_select_interface()`
API, where the rejection is explicit. OpenWrt has no DT override for this.

## Options

| Option | Assessment |
| --- | --- |
| **A. Generic `qca807x` fallback patch** | Treat SGMII-selected copper modules like fiber modules: configure `PSGMII_FIBER`, enable 1000BASE-X/100BASE-FX autodetection, select the fiber page, set `PORT_FIBRE`, and warn that the module must support 1000BASE-X fallback. **Tested in RAM: module accepted, but no link came up.** Not sufficient as-is. |
| **B. Module quirk in `sfp.c`** | Add a quirk for `OptTech` / `OTSFP-TX` (or copper modules in general) to force `1000baseX_Full` advertisement/mode. Would only help if the host/module issue is autonegotiation selection; not tested yet. |
| **C. 1000BASE-X fiber SFP + loopback** | Already accepted by in-tree `qca807x` and required for the board-support PR/fiber path anyway. Does not bring up the at-hand copper module. Validates the QCA8072 fiber path independently. |
| **D. QSGMII+SGMII package mode** | Ruled out: IPQ4019 switch is PSGMII-only and `qca807x` package-mode validation expects PSGMII for all PHYs; switching modes breaks `ether1` (tried as package mode 4). |
| **E. Module 88E1111 mode / host SGMII investigation** | Promising next step: understand how RouterOS gets 100 Mbit/s operation, whether QCA8072 combo SerDes is actually being driven as SGMII or whether the module's 88E1111 must be switched to SGMII/attached as a PHY. `CONFIG_MARVELL_PHY` is currently disabled in the test image; the module PHY is detected on MDIO-over-I2C but unbound. In Linux 6.18 an unattached SFP module PHY does not run `config_init`, so simply enabling the driver may not be enough. |

## Candidate test patch and hardware test result

Stored in the gitignored work area at
`tmp/sfp-bringup/900-net-phy-qca807x-accept-sgmii-sfp.patch` (also built into
the test image). Effective change for 6.18.68:

```c
	dev_info(&phydev->mdio.dev, "%s SFP module inserted\n", phy_modes(iface));

	if (iface == PHY_INTERFACE_MODE_SGMII)
		dev_warn(&phydev->mdio.dev,
			 "SGMII SFP module, trying 1000Base-X fallback\n");

	switch (iface) {
	case PHY_INTERFACE_MODE_SGMII:
	case PHY_INTERFACE_MODE_1000BASEX:
	case PHY_INTERFACE_MODE_100BASEX:
		/* existing fiber-mode configuration unchanged */
```

For Linux master with `phy_port`, the upstream equivalent would follow
`at803x`: add `PHY_INTERFACE_MODE_SGMII` and a 1000BASE-T full capability to
the MII port, and warn/continue in `qca807x_configure_serdes()` (hardware is
still put in 1000BASE-X fiber mode). That should be a separate generic Linux
netdev fix, not part of board DTS support.

### Test image

- File: `tmp/sfp-bringup/initramfs-sfp-sgmii-fallback.bin`
- SHA-256: `ba01bd1802db1a468fa2ca215a978212826d9d26aed054c7f64ccd4ceb5ac842`
- Built from OpenWrt snapshot + Linux 6.18.68 with the candidate patch,
  `ethtool` 7.2 (`ethtool` tiny variant), and a test-only
  `/etc/uci-defaults/99-netboot-no-dhcp` overlay (`dhcp.lan.ignore=1`) to
  avoid serving DHCP on the production LAN. **Test-RAM only; do not flash.**
- Captures: `tmp/sfp-bringup/openwrt-sfp-capture.txt`,
  `tmp/sfp-bringup/sfp-matrix-result.txt`,
  `tmp/sfp-bringup/sfp-matrix2-result.txt`.

### Observed state

- Boot log:
  `sgmii SFP module inserted` followed by
  `SGMII SFP module, trying 1000Base-X fallback`. SFP state:
  `Module state: present`, `Device state: up`, `Main state: link_up`,
  `tx_disable: 0`, `rx_los: 1`. `sfp1` remained `NO-CARRIER` and Archer port 1
  remained down.
- QCA8072 combo PHY4 after module insert:
  `reg31=0x0533` (mode 3 PSGMII combo, fiber page, bit8 1000BASE-X),
  `reg0=0x1140`, `reg1=0x61c9` (link down), `reg4=0x01e0`, `reg26=0x0001`
  (media-select status has neither copper nor 1000BASE-X detected bit set),
  `reg5=0x0000`, MMD7 `0x807e=0x0009` (fiber auto-detect enabled),
  MMD3 `0x805a=0x3000`. Package control PHY5: `reg0=0x005f`,
  `reg11=0x008a`, MMD1 `0x6d=0x220c`.
- Module PHY (`i2c:sfp:16`, ID `0x01410cc2`, Marvell 88E1111) was detected
  but unbound because `CONFIG_MARVELL_PHY` is not enabled. Module page-0
  registers after reset: `reg0=0x1140`, `reg1=0x7949` (copper link down),
  `reg4=0x0de1`, `reg5=0x41e1`, `reg9=0x0600`, `reg27=0x829c`
  (legacy GBIC 1000BASE-X without auto-negotiation).
- Manual register combinations tried on the running patch (none linked):
  - Module `reg27`: `0x829c`, `0x8298`, `0x9298`, `0x0298`, `0x029c`,
    `0x8294` (including SGMII mode 4), with module soft reset `0x9140` and
    copper/fiber-page advertisement/BMCR writes (`reg4=0x0de1/0x01a0`,
    `reg0=0x1340`).
  - QCA PHY4 BMCR `0x1140`, `0x0140` (AN off), `0x1340`, `0x1200`; advert
    `0x01e0`, `0x01a0`, `0x0020`, `0x0000`; RouterOS-style EEE disable
    (`MMD3 0x805d=0x1000`, `MMD7 0x3c=0`) and `reg31=0x0503` / AN restart.
  - QCA package control PHY5 `reg0` reset toggle `0x001f`/`0x005f` was
    attempted; **clearing bit 6 of PHY5 reg0 at runtime dropped the internal
    PSGMII link to the IPQ4019 and made the router unreachable**. A physical
    power cycle is required after that experiment. Do not perform runtime
    package SerDes resets without an automatic dead-man reboot/watchdog and
    preferably avoid them outside a controlled boot-time driver change.
  - QCA package mode 4 (QSGMII+SGMII) tested earlier broke `ether1` PSGMII;
    recovered by dead-man reboot.

## Clean-room firmware RE and candidate implementation (2026-12-24)

An isolated offline RE session analyzed the RouterOS 7.25.2 `ath8327.ko` /
`phy_helper.ko` / `switch.ko` / `dakota_eth.ko` and board DTB paths. Its
sanitized behavioral specification is `docs/sfp-routeros-behavior-spec.md`.
Key results: RouterOS does not initialize or access the module 88E1111 over
MDIO-over-I2C; it reads the SFP EEPROM only to classify copper/100FX modules,
never sets MMD7 `0x807e`, and has a larger conditional QCOM package/PSGMII
calibration path whose live branch remains open. RAM hardware testing then
identified the actual OpenWrt blocker: cage TX_DISABLE on GPIO27 is
physically active-low, so `GPIO_ACTIVE_HIGH` held the module transmitter
disabled. With `tx-disable-gpios` set to `GPIO_ACTIVE_LOW` and only
`case PHY_INTERFACE_MODE_SGMII:` added to `qca807x_sfp_insert()`, the stock
in-tree driver links at 1 Gbps/full, passes bidirectional traffic with zero
errors, handles forced 100 Mbit/s copper negotiation with the host reporting
1 Gbps/full, and recovers from `sfp1` down/up. The module 88E1111 remains
unbound/default (`reg27=0x829c`). The minimal clean-room patch is
`patches/openwrt-0002-ipq40xx-add-QCA8072-copper-SFP-support.patch`,
documented in `docs/sfp-cleanroom-implementation.md`. Negative control with
active-low DTS but unmodified upstream `qca807x` still rejects the module
(`Incompatible SFP module inserted`, SFP state error/down, `tx_disable:1`,
`sfp1` no-carrier). Throughput under OpenWrt was measured with SFP hardware
counters verified: `iperf3` via C7 CPU endpoint 290 Mbit/s (devVM→C7) /
248 Mbit/s (C7→devVM) limited by C7 MIPS CPU; with C7 switch hairpin and
OpenWrt endpoint single-stream 756.9 Mbit/s push / 935.2 Mbit/s pull and
4-stream aggregate ~919 Mbit/s both directions. Physical hotplug was
RAM-validated on 2026-12-24 (multiple remove/reinsert cycles with
mod-def0/LOS and carrier transitions, EEPROM re-read, link/traffic/counter
recovery); fiber 1000BASE-X loopback remains pending.

## Further diagnostics / next steps

Copper operation is now RAM-validated and throughput-benchmarked as above.
Remaining SFP work is fiber 1000BASE-X loopback validation.

1. **Resolve the 100 Mbit/s discrepancy:** determine how RouterOS makes the
   module operate at 100 Mbit/s. OpenWrt hardware testing confirmed the
   module itself renegotiates the copper side (ping passes with Archer WAN
   forced to 100BASE-TX while the host stays linked/reported 1 Gbps/full).
   Static analysis of RouterOS `ath8327.ko`/`phy_helper.ko` shows
   `reg31=0x0503`, EEE disable via MMD3 `0x805d=0x1000` + MMD7 `0x3c=0`, a
   special `SP7041-E` quirk, and AN restart for SFP, but no obvious
   MDIO-over-I2C PHY configuration; exact host SerDes rate/media detail
   remains open.
2. **Module 88E1111 driver/config path:** test an image with
   `CONFIG_MARVELL_PHY=y` (`kmod-phy-marvell`) and inspect whether the module
   PHY binds and runs `config_init`. If the 6.18 SFP core does not initialize
   an unattached module PHY, add a controlled test-only path to configure the
   module PHY for the chosen host mode (SGMII vs 1000BASE-X) and re-test.
3. **QCA8072 SerDes initialization:** compare the upstream qca807x driver path
   against RouterOS writes and verify whether a package SerDes reset is
   required after changing the package mode from all-copper to combo fiber.
   If testing live, run a dead-man reboot or hardware watchdog first; do not
   reset PHY5 at runtime on the production LAN without recovery armed.
4. **Independent fiber validation:** test a known 1000BASE-X fiber SFP with an
   optical loopback (and a second station if available) to confirm that the
   QCA8072 combo fiber path itself links under OpenWrt. This separates a QCA
   SerDes/init issue from a module/88E1111 compatibility issue.
5. **Capture on failure:** keep using the VRRP-protected production setup, but
   arm automatic recovery before any risky PHY/SerDes register changes and
   stop the netboot server before leaving the router for a power cycle so it
   falls back to RouterOS on NAND.
