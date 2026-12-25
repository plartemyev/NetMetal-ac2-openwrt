# IPQ4019 watchdog notes (NetMetal ac²)

Platform-specific operational notes for the IPQ4019 KPSS watchdog, from
RAM-block bring-up and recovery testing on 2026-12-24. These are notes for
test harnesses and production OpenWrt images; no device-specific secrets
are included.

## Hardware and device tree

- Node: `watchdog@b017000` in `arch/arm/boot/dts/qcom/qcom-ipq4019.dtsi`,
  compatible `"qcom,kpss-wdt-ipq4019", "qcom,kpss-wdt"`, reg
  `<0xb017000 0x40>`, clock `sleep_clk` (fixed 32 kHz in the upstream dtsi).
- The node is **disabled** in the upstream dtsi; the board DTS must enable
  it, for example:
  ```dts
  &watchdog {
      status = "okay";
      timeout-sec = <30>;
  };
  ```
- KPSS register layout (`drivers/watchdog/qcom-wdt.c`, offsets from
  `0xb017000`):
  - `0x04` reset (`WDT_RST`, write 1 to restart countdown)
  - `0x08` enable (`WDT_EN`, bit 0 `QCOM_WDT_ENABLE`)
  - `0x0c` status (`WDT_STS`)
  - `0x10` bark timeout, `0x14` bite timeout (ticks)
- The 32 kHz clock gives a 30.5 µs tick. `match_data_kpss.max_tick_count` is
  `0xFFFFF` (20 bits), so the driver's maximum timeout is
  `0xFFFFF / 32000 ≈ 32.7 s`. Asking for `timeout-sec = <60>` is rejected
  and falls back to the 30 s default:
  `watchdog: b017000.watchdog: DT supplied timeout (60) out of range;
  falling back to default timeout (30)`.
  Keep the configured timeout at 30 s or less.

## Kernel driver and config

- Enable `CONFIG_WATCHDOG=y`, `CONFIG_WATCHDOG_CORE=y` and
  `CONFIG_QCOM_WDT=y` (OpenWrt `config-6.18` already has these as `=y`).
- `qcom_wdt_probe()` enables `sleep_clk` with `devm_clk_get_enabled()`
  before touching the watchdog registers. If `WDT_EN` is already set when
  the driver probes (for example Linux was booted with the watchdog armed
  early, or RouterBOOT left it running), the driver restarts it with the
  DT/default timeout and marks `WDOG_HW_RUNNING`.
- OpenWrt carries `302-arm-compressed-set-ipq40xx-watchdog-to-allow-boot.patch`
  and `CONFIG_ARCH_QCOM_IPQ40XX_BOOT_COMPRESSED_PET_WATCHDOG_EARLY=y`.
  The decompressor only adjusts the timeout if the watchdog is already
  enabled by RouterBOOT; it does not enable a disabled watchdog. Our
  test-only decompressor variant armed `WDT_EN` unconditionally with a
  30/60 s timeout; the driver then saw `WDT_EN` set and logged
  `watchdog0 running and kernel based pre-userspace handler disabled` when
  `WATCHDOG_HANDLE_BOOT_ENABLED` was disabled.
- Two options matter for a watchdog that actually recovers hangs:
  - `CONFIG_WATCHDOG_HANDLE_BOOT_ENABLED=y` (upstream default) makes the
    kernel watchdog core continue pinging a boot-enabled watchdog from a
    kernel worker until userspace opens `/dev/watchdog`. That is good for
    boot safety, but means a kernel hang after probe may not reset the board
    unless a userspace process is responsible for feeding it. For strict
    "userspace failed to start -> reset" behaviour, set it to `n`.
  - `CONFIG_WATCHDOG_NOWAYOUT=y` makes closing `/dev/watchdog` (or a
    userspace petter exiting) fail to disarm the watchdog. On this platform
    it is useful for test images so a dead petter causes recovery rather
    than silently disabling the watchdog.
- Device node: with OpenWrt's current config, `CONFIG_DEVTMPFS` is not set.
  procd early init scans `/sys/dev/char` (`mkdev("*", 0600)`) and creates
  `/dev/watchdog` (10:130) automatically when `qcom_wdt` is built-in
  (`CONFIG_QCOM_WDT=y`). The production patch set does not modify
  `initramfs-base-files.txt` and does not add a static node; the 2026-12-25
  production RAM boot showed `/dev/watchdog` present as char 10:130 and held
  open by procd. Verify the node in a flashed image if the driver is ever
  built as a module.

## Userspace recipe used in RAM tests

- A small static petter opened `/dev/watchdog`, set the timeout with
  `WDIOC_SETTIMEOUT` (30 s) and sent `WDIOC_KEEPALIVE` every 5 s.
- To cover the interval between kernel boot and OpenWrt `rc.local`, the
  initramfs `/init` copied the rootfs to `/new_root`, started the petter
  chrooted into `/new_root` with a marker path, then `switch_root`ed.
  The petter stopped feeding the watchdog if `/tmp/boot-ok` was not
  created by `rc.local` within ~120 s. The hardware watchdog then reset
  the board to RouterBOOT -> RouterOS/memory boot fallback.
- `panic=15 oops=panic` on the kernel command line turns oopses/panics into
  an automatic reboot instead of an indefinitely hung box.
- A separate deadman (`sleep 240; echo b > /proc/sysrq-trigger`) in
  `rc.local` is useful for tests where the kernel is alive but the network
  never comes up; it reboots back to the NAND RouterOS when the netboot
  server has stopped. It is not needed for production.
- In test images the watchdog prevented manual power cycles after a boot
  failure; kernel logs persisted on the USB flash drive. RouterOS exposes
  the drive as `usb1-part1/...` and supports SCP, so logs can be read
  without booting another OpenWrt image.

## Verified observations

- `qcom_wdt` probes at ~6 s during boot (`b017000.watchdog`) and logs the
  timeout fallback if an invalid `timeout-sec` is supplied.
- With `WATCHDOG_HANDLE_BOOT_ENABLED=n`, a boot-armed watchdog stays armed
  and does not get auto-fed by the kernel core; userspace feeding is
  required for normal uptime.
- Test RAM boots recovered from both userspace hangs (petter deadline) and
  network-never-up (deadman) without flash writes; RouterOS came back with
  `boot-device=nand-if-fail-then-ethernet`.
- For production, enable the watchdog node with `&watchdog { status = "okay"; };`
  (already in the board patch) and use OpenWrt's standard procd watchdog
  handling: procd opens `/dev/watchdog` during early init, sets a 30 s
  timeout via `WDIOC_SETTIMEOUT`, pings every 5 s, and exposes runtime
  control through `ubus call system watchdog`. The board inherits
  `timeout-sec = <10>` from `qcom-ipq4019.dtsi`; procd overrides it to
  30 s. Verified on the 2026-12-25 production RAM boot (no custom petter or
  deadman): `ubus call system watchdog` reported status `running`, timeout
  `30`, frequency `5`; `/sys/class/watchdog/watchdog0/` showed
  `state=active`, `timeout=30`, `identity=qcom_wdt`.
  `CONFIG_WATCHDOG_NOWAYOUT=y` is optional local hardening, not required for
  the standard procd path. No custom petter, deadman reboot or test-only
  unconditional decompressor arming is needed in production.
