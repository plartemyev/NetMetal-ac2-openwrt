# SFP production snapshot and upstreaming plan (accepted 2026-12-24)

## Decision

- **Production image:** stay on the OpenWrt **6.18** snapshot with the minimal
  local patch set (board support + small `qca807x` SFP fix). Do not backport
  modern `phy_port`/`qca807x` infrastructure into 6.18 for production.
- **Upstream:** do not submit the original SGMII-acceptance patch; current
  Linux 7.4 `qca807x`/`phy_port` already accepts and links the copper SFP.
  Optional follow-up is a genuine bug report/fix for the `config_init` /
  SFP-insert ordering issue found during RAM verification.
- **Kernel version:** current upstream is Linux **7.4** (7.5 merge window);
  OpenWrt master pins `ipq40xx` to `KERNEL_PATCHVER:=6.18`. Do not target a
  future 7.13/7.14 kernel or switch the target to an arbitrary mainline
  kernel; OpenWrt kernel changes are tree-wide decisions.

## In-house OpenWrt snapshot patch set

1. **Board support:** `patches/openwrt-0001-...` includes the board DTS with
   `tx-disable-gpios = <&tlmm 27 GPIO_ACTIVE_LOW>;` and the board network /
   caldata integration.
2. **Copper SFP on 6.18:** carry the minimal `qca807x` SGMII acceptance
   patch. For local builds it can remain as the current 6.18 carry, but the
   intended generic layout is `target/linux/generic/pending-6.18/` (not an
   `ipq40xx`-only patch). It is one case addition in the old
   `qca807x_sfp_insert()` path and was hardware-validated on 6.18 for link,
   traffic, throughput, hotplug, forced 100 Mbit/s and negative control.
3. **Production watchdog:** enable the IPQ4019 watchdog node and rely on the
   standard OpenWrt/procd watchdog handling:
   - DTS:
     ```dts
     &watchdog {
         status = "okay";
         timeout-sec = <30>;  /* driver maximum is ~32.7 s */
     };
     ```
   - Kernel config: `CONFIG_WATCHDOG_NOWAYOUT=y` so a dead service/process
     cannot disarm the watchdog. `CONFIG_QCOM_WDT=y` is already set in the
     target config.
   - Use OpenWrt's standard **procd** watchdog support (procd opens
     `/dev/watchdog` during preinit and pings it; default 30 s timeout,
     5 s frequency; runtime configuration via `ubus call system watchdog`).
     Make sure `/dev/watchdog` is present in the image (major 10, minor 130
     if a static node is needed). Do not use the test-only custom petter,
     deadman reboot or unconditional decompressor arming hack in production.
4. **No standalone kmod package:** `qca807x` is built-in
   (`CONFIG_QCA807X_PHY=y`); keep using a kernel patch rather than a
   userspace/kmod package for the one-line 6.18 fix.

## Pre-production validation gates

Before using the image as a production uplink, complete the board checks
that are still pending: flash boot and repeated cold boots, sysupgrade /
failsafe, RouterBOOT Netinstall recovery, reset button and physical UART,
laptop Wi-Fi retest, and confirm SFP link/traffic/hotplug plus the production
watchdog path in the flashed image. Keep the full flash backup and recovery
runbook available.

## Upstream notes

- RAM verification on Linux 7.4 with unmodified upstream `qca807x`/`phy_port`
  confirmed module acceptance and link/traffic operation after the port is
  reconfigured post-`config_init`; the original SGMII patch is obsolete.
- Separate ordering bug observed with `CONFIG_SFP=y` and a module present at
  boot: `qca807x_phy_package_config_init_once()` writes `QCA807X_COMBO_ADDR`
  (PHY4) mode bits to `PSGMII_ALL_COPPER` after `phy_sfp_module_insert()`
  configured fiber mode, leaving the link down until a post-boot re-probe.
  A fix/report for current `net-next` is the only remaining qca807x upstream
  candidate.
- Revisit when OpenWrt moves `ipq40xx` to a kernel with `phy_port` (>=7.0):
  drop the local SGMII patch, verify cold-plug and hotplug of the SFP module,
  and ensure the upstream ordering fix is included or carried.
