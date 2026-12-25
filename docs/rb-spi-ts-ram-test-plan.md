# RB SPI sensor RAM validation test plan (2026-12-24, updated 2026-12-25)

Scope: validate the current `rb-spi-ts` hwmon series on the NetMetal ac²
hardware in RAM-boot mode only (no flash writes), covering both:

1. **Functional OpenWrt 6.18 initramfs test** — existing snapshot initramfs
   build with the reworked driver/binding adapted for Linux 6.18.
2. **Exact upstream 7.5-rc1/hwmon-next RAM test** — upstream kernel source
   (torvalds master at the 7.5 merge window; verified against hwmon-next
   `hwmon-for-v7.5-rc1`) with the exact `patches/linux-0001-*` +
   `patches/linux-0002-*` applied, plus test-only board-bringup patches.

Safety and test harness rules follow `docs/watchdog-ipq4019.md` and the
Linux 7.4 RAM verification notes in `docs/sfp-upstream-scouting.md`:

- No flash writes. RouterBOOT `boot-device=try-ethernet-once-then-nand`
  is set only for the one-shot netboot; after each run use
  `tmp/kit/ram-bench/stop-ram-bench.sh` and verify RouterOS is back with
  `boot-device=nand-if-fail-then-ethernet`.
- Reuse the proven USB logging/watchdog routines from
  `tmp/sfp-latest-test/`:
  - initramfs `/init` wrapper mounts the USB flash drive (`vfat,sync`),
    writes `init-boot.log` (dmesg + boot state) and a live `/dev/kmsg`
    stream (`kernel-live.log`), copies rootfs to tmpfs, starts the static
    `watchdog-pet` with `/tmp/boot-ok` marker, then `switch_root`s.
  - static nodes `/dev/watchdog` (10:130), `/dev/kmsg` (1:11),
    `/dev/sda` (8:0), `/dev/sda1` (8:1).
  - `/etc/rc.local` enables netconsole on the configured test path, logs
    `netconsole-startup-marker`, touches `/tmp/boot-ok`, and arms a 240 s
    SysRq deadman reboot.
  - static `watchdog-pet` opens `/dev/watchdog`, sets 30 s timeout, pets
    every 5 s, and stops petting if `/tmp/boot-ok` is absent after 120 s.
- Test rootfs has static LAN `172.16.0.251/24` (`ether1`/`sfp1`), DHCP/RA/
  DHCPv6 disabled, SSH authorized key, and no production DHCP service.
- Start/stop via `tmp/kit/ram-bench/start-ram-bench.sh` and
  `stop-ram-bench.sh` (Pi BOOTP/TFTP server at 172.16.0.22, RouterOS SSH
  admin at 172.16.0.251). Save logs under `tmp/rb-spi-test/`.

## Test images and variants

### A. OpenWrt 6.18 functional image

- Update `patches/openwrt-0003-*` / snapshot tree carry:
  - new `980-hwmon-rb-spi-ts.patch` with the reworked driver (Linux 6.18
    adaptation: `devm_kzalloc()` instead of `devm_kzalloc_obj()`, identical
    behavior/ABI/DT validation otherwise) and reworked binding.
  - board DTS: node `sensor@1` with `compatible = "mikrotik,rb-spi-ts"`,
    `reg = <1>`, `spi-max-frequency = <1000000>`,
    `mikrotik,vaux-lsb-microvolt = <13750>`, CS1 GPIO45 wiring and no
    GPIO45 hog.
- Build snapshot initramfs with the same test harness:
  - `/init` wrapper from `tmp/sfp-latest-test/initramfs-init.sh`;
  - `/usr/bin/watchdog-pet` static binary;
  - `/etc/rc.local` USB/netconsole/watchdog marker/deadman script;
  - initramfs static device nodes as above.
- Negative control: DTB variant without the sensor node (restore single
  `cs-gpios = <&tlmm 12 GPIO_ACTIVE_LOW>` and GPIO45 output-high hog).

### B. Exact upstream 7.5-rc1/hwmon-next image

- Upstream source: `torvalds/linux` master `a79543c10b2022bb...` (7.5
  merge window, the content that becomes 7.5-rc1; hwmon subtree matches
  `groeck/linux-staging` `hwmon-next` at `hwmon-for-v7.5-rc1`
  `cc857992480e1d4a...`; note `v7.5-rc1` tag is not published yet on
  2026-12-24).
- Apply exact upstream series `patches/linux-0001-*` and
  `patches/linux-0002-*` to the kernel tree; enable
  `CONFIG_SENSORS_RB_SPI_TS=y` (and `CONFIG_HWMON=y`).
- Test-only board bring-up equivalent to Linux 7.4 RAM test:
  - OpenWrt ipq40xx SoC/network patches (700-712 etc.) and board DTS
    (with explicit MAC addresses, watchdog `timeout-sec = <30>`, test bootargs,
    `sensor@1` node + `spi-max-frequency = <1000000>` +
    `mikrotik,vaux-lsb-microvolt = <13750>`);
  - `qca8k-ipq4019` PSGMII self-test skip of SFP port 5;
  - test-only early watchdog decompressor arming (`head.S`, 60 s) and
    rootfs/initramfs USB logging/watchdog harness.
- Negative control: build alternative DTB without `sensor@1` (and restore
  GPIO45 output-high hog); boot same kernel image with variant DTB.

## Test procedure (per boot)

1. With RouterOS running, record RouterOS health before the test: capture
   at least 5 `/system health print` outputs spaced ~2 s (save raw output to
   `tmp/rb-spi-test/<run>/routeros-health-before.txt`); record RouterBOOT
   settings and verify `boot-device=nand-if-fail-then-ethernet` before
   start.
2. Verify image SHA-256 and that test rootfs does not enable DHCP/RA.
3. Run `tmp/kit/ram-bench/start-ram-bench.sh <image>`; wait for SSH at
   172.16.0.251. Capture USB logs (`/mnt/usb/init-boot.log`,
   `/mnt/usb/kernel-live.log`) or retrieve from USB partition after restore.
4. Run test script on RAM-booted OpenWrt capturing (`run.txt`):
   - `uname -a`, model, SPI devices/drivers;
   - hwmon devices/names, labels and input values (expect `in0`=VAUX,
     `temp1`=board, no `in1_*`/VBATT);
   - 20 hwmon read cycles (`in0_input`, `temp1_input` min/max/median);
   - `cat /sys/bus/spi/devices/spi0.1/modalias` or probe evidence; record
     `spi-max-frequency`/devicetree sensor node properties;
   - MTD partition hashes before/after cycles;
   - GPIO45/GPIO12 state;
   - dmesg SPI/hwmon/errors/warnings/oops and tail.
5. Save positive run output; verify watchdog/netconsole/deadman markers and
   USB logs captured boot.
6. Run negative control boot (same procedure; expect no `spi0.1`/`rb_spi_ts`
   hwmon, stable MTD hashes, CS1 idled high if hog variant).
   Also run the probe-validation negative DTBs (current revision):
   - `sensor@1` with `spi-max-frequency = <3000000>`,
   - `sensor@1` missing `spi-max-frequency`,
   - `sensor@1` missing `mikrotik,vaux-lsb-microvolt`.
   Expect a probe error diagnostic (`unsupported SPI frequency` or missing
   property) and no `rb_spi_ts` hwmon, stable MTD hashes, CS1 high and no
   SPI errors. If these are not run, state that probe rejection paths are
   static/compile-tested only.
7. Clean up with `stop-ram-bench.sh`; verify RouterOS boots and
   `boot-device=nand-if-fail-then-ethernet`; record RouterOS health after
   the run with the same 5-sample capture as step 1
   (`tmp/rb-spi-test/<run>/routeros-health-after.txt`).

## VAUX calibration provenance verification (`mikrotik,vaux-lsb-microvolt`)

Maintainer review asked how the 13750 µV/LSB value on NetMetal ac² was
derived and requested an on-hardware comparison; there is no existing
`-lsb-microvolt` precedent in mainline DT bindings. This comparison was
recorded during the 2026-12-25 current-revision RAM revalidation (results
below):

1. **RouterOS measurement (before and after RAM boots):** capture 5
   `/system health print` outputs (~2 s apart) while the router is idle on
   the same PoE supply; save raw output. RouterOS reports voltage in 0.1 V
   steps, so each displayed value has about ±0.05 V display rounding
   uncertainty (≈3.6 LSB at 13.75 mV/LSB), and ADC readings jitter by
   ±1–3 LSB.
2. **RAM hwmon measurement:** from the 20 `in0_input`/`temp1_input` cycles
   above record min/max/median, labels and timestamps. The property scaling
   is `raw * 13750 / 1000` mV (raw × 13.75 mV/LSB), so the approximate raw
   count is `round(in0_input_mV * 1000 / 13750)`. Reference the earlier
   raw-count probe range 3669–3680 from the behavior spec if raw counts are
   not separately exposed during the run.
3. **Compare and record:** for RouterOS displayed voltage `V`, the expected
   hwmon VAUX window is `V ± 0.05 V ± 3 LSB` (about ±0.09 V total). Compute
   the implied LSB interval `V_true * 1e6 / raw` (`V_true` in volts, raw
   counts → µV/LSB) using display bounds `[V - 0.05, V + 0.05]` and the
   observed raw range; verify 13750 µV/LSB lies inside and record all raw
   readings, conditions and pass/fail in the results table below.
4. **Temperature cross-check:** record RouterOS `temperature` values and
   `temp1_input` range with the same caveats (1.445 °C/LSB quantization,
   ±1–3 LSB jitter, RouterOS hysteresis/filtering); do not claim agreement
   tighter than quantization/run-to-run variation.

### Earlier VAUX comparison data (pre-follow-up revisions, for reference)

| Run / revision | RouterOS `/system health` | hwmon VAUX | Notes |
| --- | --- | --- | --- |
| Earlier revision (2026-12-24, `in2` + `mikrotik,vaux-scale = <55 4>`) | 50.4–50.5 V, 12–13 °C | 50448–50476 mV | VBATT `in1` 0 mV; temp 10220–11665 m°C |
| OpenWrt 6.18 pre-follow-up (`in1`=VAUX) | 50.4–50.5 V, 12–13 °C | 50490–50504 mV | 20 cycles; temp 10220–13110 m°C |
| Upstream 7.5/hwmon-next pre-follow-up (`in1`=VAUX) | 50.4–50.5 V, 12–15 °C across runs | 50545–50573 mV | 20 cycles; temp 11665–14555 m°C |

Raw counts 3669–3680 (black-box probing / behavior spec) at 13750 µV/LSB
span 50.45–50.60 V; the 0.1 V RouterOS display steps and ADC jitter bound
the comparison to roughly ±0.1 V. Do not treat the pre-follow-up rows as
current-revision evidence.

### Current-revision RAM revalidation results (2026-12-25)

| Run / kernel | RouterOS health before (V, °C) | RouterOS health after (V, °C) | hwmon `in0_input` min–max (mV) | hwmon `temp1_input` min–max (m°C) | Implied LSB interval / consistency | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| OpenWrt 6.18 positive | 50.4 V, 15 °C (5/5 samples) | 50.4 V, 14 °C (5/5 samples) | 50435–50463 | 11665–13110 | raw ≈3668–3670; implied 13719–13754 µV/LSB contains 13750 | labels VAUX/board; 20/20 reads; SPI 1 MHz; MTD 6/6 unchanged |
| Upstream 7.5/hwmon-next positive | 50.4–50.5 V, 19 °C (5 samples) | 50.4 V, 15 °C (5 samples) | 50504–50531 | 13110–14555 | raw ≈3673–3675; implied 13701–13763 µV/LSB contains 13750 | labels VAUX/board; 20/20 reads; SPI 1 MHz; MTD 3/3 unchanged |

Raw counts are estimated from the hwmon millivolt value as
`round(in0_input_mV * 1000 / 13750)` because the driver exposes only the
scaled value. Combined current-revision bounds are raw 3668–3675 and
RouterOS display range 50.4–50.5 V → implied 13701–13781 µV/LSB, containing
13750 µV/LSB within the 0.1 V display and 1–3 LSB jitter uncertainty.

## Acceptance criteria

- Positive (both kernels):
  - `spi0.1` bound to `rb-spi-ts`; hwmon `name=rb_spi_ts`;
  - attributes: `in0_label=VAUX`, `in0_input` ~50.4-50.5 V,
    `temp1_label=board`, `temp1_input` ~10-15 °C (matching RouterOS
    health within ADC quantization/run-to-run noise); no `in1_*`/VBATT
    attribute;
  - 20 cycles stable; no SPI/hwmon/oops/error dmesg; MTD hashes unchanged;
  - GPIO45 (CS1) idles high; no flash writes;
  - sensor node has `spi-max-frequency = <1000000>`; negative DTBs with
    missing/3 MHz `spi-max-frequency` and missing
    `mikrotik,vaux-lsb-microvolt` reject probe with no `rb_spi_ts` hwmon.
- VAUX calibration provenance:
  - pre/post RouterOS health voltage readings, hwmon `in0_input` range,
    implied LSB interval and comparison are recorded; 13750 µV/LSB is
    consistent within RouterOS 0.1 V display resolution and 1–3 LSB ADC
    jitter (or the value/provenance is corrected before posting).
- Negative control (both kernels):
  - no `spi0.1` device / `rb_spi_ts` hwmon; MTD hashes unchanged; CS1 idled
    high; no SPI errors.
- Harness:
  - USB `init-boot.log` and `kernel-live.log` present with boot output;
    watchdog petter starts and `/tmp/boot-ok` marker created; router
    recovers to RouterOS after stop script.

## Execution results (2026-12-25, current revision)

Seven RAM boots were run on the NetMetal ac² (2 positive, 2 negative-control,
3 probe-validation negative DTBs). No flash writes were performed; RouterOS
was restored after every boot with `boot-device=nand-if-fail-then-ethernet`
verified in each stop/health log. Raw private logs are under
`tmp/rb-spi-test/{linux75-followup-pos,linux75-followup-neg,ow618-followup-pos,ow618-followup-neg,ow618-followup-neg-freq-high,ow618-followup-neg-freq-missing,ow618-followup-neg-vaux-missing}/`.

| Test | Image sha256 (prefix) | Kernel | hwmon / probe result |
| --- | --- | --- | --- |
| OpenWrt 6.18 positive | `d9033f637a50…` | 6.18.68 | `spi0.1`→`rb-spi-ts`; `hwmon0` `rb_spi_ts`; `in0=VAUX 50435..50463 mV`, `temp1=board 11665..13110 m°C`; no `in1_*`; 20/20 reads, 0 errors |
| OpenWrt 6.18 negative | `0d93d6a18464…` | 6.18.68 | no `spi0.1`/`rb_spi_ts`; only `ath10k_hwmon`; 20 cycles no driver |
| Upstream 7.5 positive | `c12118d4eb58…` | `7.4.0-rbspi75+` #2 (torvalds master `a79543c`, 7.5 merge window / hwmon-for-v7.5-rc1, built 2026-12-25) | `spi0.1` probe return 0; `hwmon0` `rb_spi_ts`; `in0=VAUX 50504..50531 mV`, `temp1=board 13110..14555 m°C`; no `in1_*`; 20/20 reads, 0 errors |
| Upstream 7.5 negative | `266983bcbb21…` | same | no `spi0.1`/`rb_spi_ts`; 20 cycles no driver |
| OpenWrt 6.18 probe: `spi-max-frequency = <3000000>` | `1fe46ae3b382…` | 6.18.68 | sensor node present; probe rejected: `rb-spi-ts spi0.1: error -EINVAL: unsupported SPI frequency 3000000 Hz` / probe failed -22; no `rb_spi_ts` hwmon; 20 cycles no driver |
| OpenWrt 6.18 probe: missing `spi-max-frequency` | `2d949009413a…` | 6.18.68 | sensor node present; probe rejected: `unsupported SPI frequency 50000000 Hz` (controller max) / probe failed -22; no `rb_spi_ts` hwmon; 20 cycles no driver |
| OpenWrt 6.18 probe: missing `mikrotik,vaux-lsb-microvolt` | `5b68be62ee2e…` | 6.18.68 | sensor node present; probe rejected: `missing mikrotik,vaux-lsb-microvolt` / probe failed -22; no `rb_spi_ts` hwmon; 20 cycles no driver |

Positive-run details and VAUX calibration comparison:

- OpenWrt 6.18 positive (`ow618-followup-pos`): RouterOS health before
  50.4 V / 15 °C (5/5), after 50.4 V / 14 °C (5/5). `in0_input`
  50435–50463 mV → raw ≈3668–3670; display 50.4 V true range
  [50.35, 50.45] V gives implied LSB interval 13719.35–13754.09 µV/LSB,
  containing 13750. Observed hwmon window 50.435–50.463 V is inside the
  expected 50.4 V display ±0.05 V ±3 LSB window (50.309–50.491 V).
  `temp1_input` 11665–13110 m°C (11.665–13.110 °C) vs RouterOS 14–15 °C
  (1.445 °C/LSB quantization, ±1–3 LSB jitter, RouterOS filtering).
- Upstream 7.5 positive (`linux75-followup-pos`): RouterOS health before
  50.4–50.5 V / 19 °C, after 50.4 V / 15 °C. `in0_input` 50504–50531 mV
  → raw ≈3673–3675; display range 50.4–50.5 V → true range [50.35, 50.55]
  V gives implied LSB interval 13700.68–13762.59 µV/LSB, containing 13750.
  Observed hwmon window 50.504–50.531 V is inside the expected window for
  displayed 50.4–50.5 V (50.309–50.591 V). `temp1_input` 13110–14555 m°C
  (13.110–14.555 °C) vs RouterOS 15–19 °C around the run.
- `spi-max-frequency = <1000000>` and `mikrotik,vaux-lsb-microvolt =
  <13750>` were present in the positive DTBs; the probe-rejection DTBs
  varied only those properties. Missing `spi-max-frequency` is resolved by
  the SPI core to the controller maximum (50 MHz on `spi-qup`) and rejected
  by the driver's 2.5 MHz check.
- MTD hashes before/after the 20 hwmon cycles were byte-identical in all
  seven runs. OpenWrt 6.18 exposed all six partitions (immutable `Qualcomm`
  `a64902db…`, `hard_config` `62e4a4e9…`, `dtb_config` `3abe3819…` matched);
  the upstream test-only DTS exposed three partitions because OpenWrt's
  `routerbootpart.c` parser is not in mainline 7.5 (`mtd0` `Qualcomm`
  `a64902db…` matched, `mtd1`/`mtd2` unchanged per run).
- GPIO45 (CS1) idled `out high` and GPIO12 high in all runs (two-GPIO CS on
  positives, hog on negatives); no SPI/hwmon/oops/errors in dmesg other
  than the expected probe rejection diagnostics.
- Watchdog `qcom_wdt` was `active`, timeout 30 s, `/tmp/boot-ok` created and
  `watchdog-pet` running in the positive runs; USB logs were captured in
  all runs (OpenWrt from `/etc/rc.local`: `init-boot.log` 18,128–18,297 B,
  `kernel-live.log` 612,300–734,562 B; upstream early `/init`:
  `init-boot.log` 79,892–79,976 B, `kernel-live.log` 497,411–583,807 B).
- Full image hashes:
  - OpenWrt 6.18 positive: `d9033f637a504f7e02c03f756b69dbb6a4625107633df71f6d44bdbb39389816`
    (8,814,956 B; DTB `50ce3ce1c421…`);
  - OpenWrt 6.18 negative: `0d93d6a18464c74ccdfd0f0cce95b317032af75549d8c92b607cccdb5eec87fe`;
  - OpenWrt probe negatives: 3 MHz `1fe46ae3b3827012456aabd70aa094ff656a7aaac76ddb134f8e2e83504d68d9`,
    missing freq `2d949009413ae4296d231980b1bf10f386150326707fbe87977f2d2bb3a402bf`,
    missing VAUX `5b68be62ee2e5d972c181067644d0a0e9024fb6e89e8b3df4c291ff634101cdb`;
  - Upstream 7.5 positive: `c12118d4eb587a3dcd24a05b6d8e03667611304bb965c7476ff53f1f25b21eb4`
    (9,387,560 B; DTB `.appended_dtb` 18,448 B);
  - Upstream 7.5 negative: `266983bcbb21b0e26be374e8dd247b23da952be2d63b5e4d30f7402ad2eeae21`.

## Execution results (2026-12-24, pre-follow-up revision, historical)

Note: these results are from the revision that exposed `in0=VBATT` and
`in1=VAUX` and are superseded by the 2026-12-25 current-revision results
above; retained for history.

All four RAM boots succeeded; no flash writes were performed and RouterOS
was restored after each run with `boot-device=nand-if-fail-then-ethernet`.

| Test | Image sha256 (prefix) | Kernel | hwmon result |
| --- | --- | --- | --- |
| OpenWrt 6.18 positive | `d7ca8a229ca2…` | 6.18.68 | `spi0.1`→`rb-spi-ts`; `hwmon0` `rb_spi_ts`; `in0=0`, `in1=50490..50504 mV`, `temp1=10220..13110 m°C`; labels VBATT/VAUX/board; 20/20 reads |
| OpenWrt 6.18 negative | `31e858c0df97…` | 6.18.68 | no `spi0.1`/`rb_spi_ts`; only `ath10k_hwmon`; 20 cycles no driver |
| Upstream 7.5 positive | `2267370ef99f…` | `7.4.0-rbspi75+` (torvalds master `a79543c`, 7.5 merge window / hwmon-for-v7.5-rc1) | `spi0.1` probe return 0; `hwmon0` `rb_spi_ts`; `in0=0`, `in1=50545..50573 mV`, `temp1=11665..14555 m°C`; labels VBATT/VAUX/board; 20/20 reads |
| Upstream 7.5 negative | `ca2bbf4f50c5…` | same | no `spi0.1`/`rb_spi_ts`; 20 cycles no driver |

Notes:

- `in0_input` remained 0 mV (VBATT unconnected); `in1_input` matched
  RouterOS `/system health` 50.4–50.5 V; board temperature was
  10.22–13.11 °C (OpenWrt) and 11.67–14.56 °C (upstream) vs RouterOS
  12–15 °C across runs (1.445 °C quantization, no filtering).
- MTD hashes before/after the 20 hwmon cycles were byte-identical in all four
  runs. OpenWrt 6.18 exposed all six partitions (immutable `Qualcomm`
  `a64902db…`, `hard_config` `62e4a4e9…`, `dtb_config` `3abe3819…` matched);
  the upstream test-only DTS exposed three partitions because OpenWrt's
  `routerbootpart.c` parser is not in mainline 7.5; `mtd0` `Qualcomm`
  matched and `mtd1`/`mtd2` hashes were unchanged across each run.
- GPIO45 (CS1) idled `out high` in all runs (two-GPIO CS on positives, hog on
  negatives); GPIO12 high; no `rb-spi`/SPI/hwmon errors or oops in dmesg.
- Watchdog `qcom_wdt` was `active`, timeout 30 s, `/tmp/boot-ok` created and
  `watchdog-pet` running in every run. USB logs were captured:
  - OpenWrt 6.18: `/init` early USB mount could not see the drive because USB
    storage/vfat are modules on 6.18; the same log files are written from
    `/etc/rc.local` after kmodloader (`init-boot.log` 18,128 B for both
    runs, `kernel-live.log` 378,595/408,937 B).
  - Upstream 7.5: early `/init` mounted USB and wrote `init-boot.log`
    (79,980/79,900 B; `kernel-live.log` appends 263,698/350,164 B).
- RouterOS final health read `50.4 V / 15 C`; `boot-device` verified
  `nand-if-fail-then-ethernet`. Raw private logs are under
  `tmp/rb-spi-test/{ow618-pos2,ow618-neg,linux75-pos,linux75-neg}/`.
