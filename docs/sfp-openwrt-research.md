# SFP copper-module bring-up research (OpenWrt)

Offline research and build-only validation, 2026-12-23. Hardware RAM-boot
test of the candidate fix is still pending. Baseline RouterOS behaviour is in
`docs/sfp-routeros-diagnostics.md`.

## Problem

The inserted **OptTech OTSFP-TX** copper SFP identifies as 1000BASE-T in its
SFF-8472 base EEPROM (transceiver code `e1000_base_t`, 8B/10B encoding, RJ45).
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
- Therefore the only available SFP cage mode is PSGMII + combo fiber
  (1000BASE-X/100BASE-FX). There is no true SGMII mode for the SFP SerDes.
- The OTSFP-TX datasheet states that 10/100/1000BASE-T operation requires a
  host SGMII interface, and that with a SerDes that does not support SGMII the
  module operates at **1000BASE-T only** (1000 Mbit/s). Many 1000BASE-T SFP
  modules auto-detect 1000BASE-X and work on 1000BASE-X-only hosts; this is
  exactly the case the mainline `at803x` driver already accommodates:

  ```c
  /* Some copper modules detected as having a preferred SGMII
   * interface do default to and function in 1000Base-X mode ... */
  ```

  `at803x` (including the newer `phy_port` conversion in Linux master)
  advertises SGMII + `1000baseT_Full` for these PHYs, warns when the selected
  interface is SGMII, and relies on the module's 1000BASE-X fallback.
- RouterOS links the same module at 1 Gbps full duplex and passes traffic, so
  the cage/PHY/SerDes wiring works. Its monitor output does not reveal the
  host SerDes mode; the RouterOS baseline is consistent with a 1000BASE-X
  fallback at 1000 Mbit/s.

## Upstream status

As of 2026-12-23, Linux `master` (which includes the January 2026 `phy_port`
series by Maxime Chevallier) converts `qca807x` to the generic phylib SFP
handling but still registers only `PHY_INTERFACE_MODE_1000BASEX` and
`PHY_INTERFACE_MODE_100BASEX` for the combo port. OpenWrt snapshot is on
Linux 6.18.68 with the older `qca807x_sfp_insert()`/`sfp_select_interface()`
API, where the rejection is explicit. OpenWrt has no DT override for this.

## Options

| Option | Assessment |
| --- | --- |
| **A. Generic `qca807x` fallback patch** | Treat SGMII-selected copper modules like fiber modules: configure `PSGMII_FIBER`, enable 1000BASE-X/100BASE-FX autodetection, select the fiber page, set `PORT_FIBRE`, and warn that the module must support 1000BASE-X fallback. One-file change, no DTS change, mirrors `at803x`. Limited to 1000 Mbit/s on this path. Preferred first test. |
| **B. Module quirk in `sfp.c`** | Add a quirk for `OptTech` / `OTSFP-TX` that clears `1000baseT_*` and advertises `1000baseX_Full`, making unmodified `qca807x` accept it. Module-specific, not a good primary upstream solution; useful as a fallback or if the module's autonegotiation needs special handling. |
| **C. 1000BASE-X fiber SFP + loopback** | Already accepted by in-tree `qca807x` and required for the board-support PR/fiber path anyway. Does not bring up the at-hand copper module. |
| **D. QSGMII+SGMII package mode** | Ruled out: IPQ4019 switch is PSGMII-only and `qca807x` package-mode validation expects PSGMII for all PHYs; switching modes would break `ether1` too. |

## Candidate test patch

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

## Test image prepared (not yet hardware-tested)

- File: `tmp/sfp-bringup/initramfs-sfp-sgmii-fallback.bin`
- SHA-256: `ba01bd1802db1a468fa2ca215a978212826d9d26aed054c7f64ccd4ceb5ac842`
- Built from OpenWrt snapshot + Linux 6.18.68 with the candidate patch,
  `ethtool` 7.2 (`ethtool` tiny variant), and a test-only
  `/etc/uci-defaults/99-netboot-no-dhcp` overlay (`dhcp.lan.ignore=1`) to
  avoid serving DHCP on the production LAN. **Test-RAM only; do not flash.**
- The test-only patch and overlay were removed from the build tree after
  saving the image; the build tree needs a normal rebuild for production
  artifacts.
- Helper collection script: `tmp/sfp-bringup/collect-sfp.sh`.

## Further diagnostics / test plan

1. **Cheap RouterOS disambiguation (optional, before netboot):** force the
   C7 SFP link partner port to 100 Mbit/s full duplex while RouterOS is up
   and inspect `/interface ethernet monitor sfp1 once`. If RouterOS still
   links at 100 Mbit/s, RouterOS is doing SGMII (or module negotiation we do
   not understand) and the 1000BASE-X fallback assumption must be revisited.
   If it cannot link below 1000 Mbit/s, that confirms the 1000BASE-X
   fallback model.
2. **Patched RAM boot (maintenance window, no flash writes):** netboot the test
   initramfs with the SFP module/cable connected to the C7 port 1 (or an
   isolated bench). Capture `collect-sfp.sh` plus:
   - dmesg (`SGMII SFP module, trying 1000Base-X fallback`, module insert,
     whether the SFP core finds an internal module PHY via MDIO-over-I2C);
   - `/sys/kernel/debug/sfp/state` (`Module state`, `Main state`,
     `tx_disable`, `rx_los`);
   - `ethtool sfp1`, `ethtool -m sfp1` (A0/A2 EEPROM), `ethtool -S sfp1`;
   - `/sys/class/net/sfp1/{carrier,operstate,speed,duplex}` and RX/TX counter
     movement with traffic through the cage;
   - LOS/carrier toggling on cable unplug/replug.
3. **If link does not come up:** capture QCA8072 combo PHY state (chip config
   `0x1f`, media select `0x1a`, fiber AN `MMD7 0x807e`, PCS link/page),
   try `ethtool -s sfp1 speed 1000 duplex full autoneg off`, and check whether
   the module's internal PHY appears on the SFP MDIO-over-I2C bus. Then decide
   between an `sfp.c` quirk, forced-fiber/AN-bypass handling, or swapping to
   a 1000BASE-X fiber module for board validation.
4. **Expected outcome if fallback works:** 1 Gbps full duplex link, zero
   FCS/align errors, `tx_disable: 0`, `rx_los` clearing with the copper link
   up, ping/traffic through the cage, and `ethtool -m sfp1` matching the
   RouterOS EEPROM baseline. 10/100 Mbit/s is not expected on this host path
   with this module.
