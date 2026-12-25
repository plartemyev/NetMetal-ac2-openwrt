# Clean-room RB SPI sensor implementation (NetMetal ac²)

This document records the clean-room hwmon-only implementation for the
NetMetal ac² board SPI sensor, the Linux upstream series, the OpenWrt carry
patch and the 2026-12-24/25 RAM-boot validation evidence. Behavioural facts
come from `docs/rb-spi-ts-behavior-spec.md`; no vendor `ts.ko` code was
copied.

The upstream Linux series was rebased and reworked on 2026-12-24 after a
maintainer-style review (`docs/rb-spi-ts-upstream-scouting.md`). The earlier
RAM validation used the pre-review driver revision; the reworked series and
synced OpenWrt 6.18 carry were RAM-validated again on 2026-12-24 (see below).

A further maintainer-style review (`docs/rb-spi-ts-submission-review.md`)
requested changes. The 2026-12-25 follow-up drops the VBATT/in0 channel and
its unverified hardcoded scaling, exposes VAUX as `in0`, tightens SPI
mode/controller validation, requires/bounds `spi-max-frequency` (2.5 MHz
maximum; tested at 1 MHz), aligns the binding and documentation, and
addresses the driver/doc nits; a second review round is recorded in
section 6 of that review doc. The current revision was RAM-validated
positive/negative and with probe-rejection negative DTBs on 2026-12-25,
including paired RouterOS `/system health` vs hwmon VAUX calibration
measurements (section below; earlier 2026-12-24 validation is historical).

## Deliverables

- `docs/rb-spi-ts-behavior-spec.md` — sanitized protocol/scaling spec.
- `patches/linux-0000-cover-letter-hwmon-add-mikrotik-rb-spi-ts.patch` —
  git-format-patch cover letter with base commit, testing evidence,
  clean-room provenance and generated-content disclosure.
- `patches/linux-0001-dt-bindings-hwmon-add-mikrotik-rb-spi-ts.patch` —
  upstream DT binding + MAINTAINERS binding entry.
- `patches/linux-0002-hwmon-add-rb-spi-ts-driver.patch` — upstream minimal
  hwmon driver (`drivers/hwmon/rb-spi-ts.c`), hwmon documentation and index,
  Kconfig/Makefile and MAINTAINERS doc/driver entries.
- `patches/openwrt-0003-ipq40xx-add-rb-spi-ts-hwmon-support.patch` —
  separate OpenWrt carry: adds generic pending kernel patch
  `980-hwmon-rb-spi-ts.patch` (driver + binding), enables
  `CONFIG_HWMON=y` and `CONFIG_SENSORS_RB_SPI_TS=y` in
  `target/linux/ipq40xx/config-6.18`, wires `sensor@1` on `reg = <1>` at
  1 MHz with GPIO45 as CS1 (`cs-gpios` second entry) and
  `mikrotik,vaux-lsb-microvolt = <13750>`, and removes the GPIO45
  output-high hog from the board DTS. `patches/openwrt-0001-...` stays
  unchanged (safe hog without the sensor node/carry).
- `tmp/openwrt-snapshot/` build tree and generated RAM initramfs (gitignored
  private test overlay; image sha256 recorded below in private notes).

No custom `kmod-*` package is added; the driver is built-in.

## Implementation summary (rebased/reworked 2026-12-24, review follow-up 2026-12-25)

- Compatible string: only `mikrotik,rb-spi-ts`. Legacy/unverified
  `rb-spi-ts`/`rb2011-spi-ts` compatibles were removed; the stripped
  `spi_device_id` `"rb-spi-ts"` is kept for SPI module autoload/matching.
- One 9-byte full-duplex SPI frame at 1 MHz, mode 0, 8-bit words:
  TX `a6 00 e6 00 f6 00 86 00 00`; big-endian 16-bit responses at offsets
  1/3/5/7, `(be16 >> 3) & 0xfff`; invalid `0xffff` returns `-ENODATA`.
  The driver accepts only `SPI_CS_HIGH` among SPI mode bits, enforces
  8-bit words, rejects half-duplex/no-RX/no-TX controllers, and rejects
  missing or above-2.5-MHz `spi-max-frequency` values. The binding
  constrains tx/rx bus width to one lane, forbids `spi-lsb-first`, and
  requires `spi-max-frequency` bounded to the ADS7846/TSC2046 2.5 MHz
  maximum.
- Exposes standard hwmon channels: `in0_input`/`in0_label` = VAUX (`"VAUX"`)
  and `temp1_input`/`temp1_label` = board temperature
  (`1445 * (TEMP1 - TEMP0) - 273000` m°C, label `"board"`). VBATT is not
  exposed: it is unconnected on tested boards and its scaling is unverified.
- VAUX uses a required unit-bearing DT property
  `mikrotik,vaux-lsb-microvolt` (13750 µV/LSB on NetMetal ac², derived from
  RouterOS health 50.4–50.5 V at raw counts 3668–3680 across runs; RouterOS displays
  0.1 V steps → ±0.05 V rounding, ADC jitter ±1–3 LSB; exact hardware
  divider/reference open); no default raw-count-as-mV behavior. The
  binding requires the value to be derived from board measurements; there
  is no mainline `-lsb-microvolt` precedent. The 2026-12-25 RAM
  revalidation recorded paired RouterOS `/system health` and hwmon VAUX
  values: implied LSB 13719–13754 µV/LSB (OpenWrt) and 13701–13763 µV/LSB
  (upstream), both containing 13750 (see RAM validation below).
  `mikrotik,vbatt-scale` and the hardcoded VBATT 2.5 V/4:1 scaling were
  dropped.
- Driver uses `devm_kzalloc_obj()`, separate cacheline-sized DMA-safe SPI
  buffers with a compile-time `SMP_CACHE_BYTES` check, device properties
  parsed before allocations, `device_property_*()`/`dev_err_probe()`,
  `spi_sync_transfer()`, `<linux/math.h>`, `MODULE_AUTHOR`, and relies on
  hwmon-core serialization instead of a private mutex.
- No touchscreen/LCD/misc `/dev/ts`, no cached/filtered read state, no
  min/max/raw extras. The commit messages explain why the existing ads7846
  input driver is not extended and why no `ti,ads7846`/`ti,tsc2046` fallback
  is used.
- The OpenWrt carry (`patches/openwrt-0003-*`) was re-synced with this
  driver/binding (6.18 adaptation: `devm_kzalloc()` instead of
  `devm_kzalloc_obj()`) on 2026-12-25, including the 2.5 MHz
  `spi-max-frequency` requirement; it compiled cleanly with `W=1`. DTS
  remains `sensor@1` with `spi-max-frequency = <1000000>` /
  `mikrotik,vaux-lsb-microvolt = <13750>`. RAM-validated positive, negative
  control and probe-rejection negatives on 2026-12-25 (section below).

## Earlier implementation summary (RAM-validated revision)

- Compatible strings: `mikrotik,rb-spi-ts` plus legacy `rb-spi-ts` /
  `rb2011-spi-ts`; SPI device IDs for the legacy names.
- Exposed `in1_input` (VBATT raw, unconnected ~0), `in2_input` (VAUX board
  supply) and `temp1_input`; channel 0 was a hidden placeholder to keep
  vendor `in1`/`in2` numbering.
- Voltage scaling used optional `mikrotik,vbatt-scale`/`vaux-scale` rational
  properties with a 1/1 default; board DTS set `mikrotik,vaux-scale = <55 4>`
  (13.75 mV/LSB).
- Private mutex, `dev_of_node()`/`of_property_*()`, `devm_kzalloc()`,
  `__aligned(4)` buffers, `0xffff` mapped to 0.

## Static checks

Review follow-up (2026-12-25, current patches, base still `a79543c10b20`):

- `checkpatch.pl --strict --no-tree --no-signoff` via stdin: patch 1 and
  patch 2 both 0 errors, 0 warnings, 0 checks; both apply cleanly to the
  base snapshot.
- `make dt_binding_check` (dtschema 2026.12, `DT_SCHEMA_FILES` for the new
  binding), `dt-doc-validate`, `yamllint`, `dt-check-style --mode=strict`
  and `dt-validate` on the example: clean for the new binding (the base
  snapshot's unrelated `soc/qcom/qcom,eud.yaml` parse-ignore warning may
  appear when rebuilding the full schema). `dt-validate` on negative DTS
  variants reports missing `spi-max-frequency` and >2.5 MHz maximum
  diagnostics as expected.
- `rst2html --halt=warning --strict` and `make htmldocs SPHINXDIRS=hwmon`
  (exit 0; only pre-existing unrelated warnings in other hwmon docs).
- `W=1` 32-bit ARM cross-compile (GCC 15.3) of the driver built-in and as
  module; `sparse 0.6.5-rc1` `C=1` (built-in and module) and `C=2`
  (built-in): no warnings for `rb-spi-ts`. The OpenWrt 6.18 carry driver
  also compiles cleanly with `W=1`.
- Logs are in private `tmp/rb-spi-test/` (`checkpatch-review.log`,
  `dt-binding-check-review.log`, `dt-binding-negative-review.log`,
  `binding-style-review.log`, `w1-build-review.log`,
  `w1-module-build-review.log`, `sparse-c1-review.log`,
  `sparse-c2-review.log`, `sparse-module-review.log`,
  `openwrt-618-w1-review.log`, `htmldocs-review.log`).
- Test tree/files (`linux-7.5`, `final-files`, `ow980-check`, OpenWrt 6.18
  tree) were synced to the exact final patches before these checks (second
  review N3).
- Rebase onto a post-7.5-rc1/current `hwmon-next` base is still pending
  (upstream torvalds master and hwmon-next were unchanged on 2026-12-25).

Rebased series static checks (2026-12-24, pre-follow-up revision):

- Generated against current Linux 7.5 `Kconfig`, `Makefile`,
  `Documentation/hwmon/index.rst` and `MAINTAINERS` context; `git am` clean
  on that snapshot.
- `scripts/checkpatch.pl --strict --no-tree --no-signoff` via stdin: patch 1
  and patch 2 both 0 errors, 0 warnings, 0 checks.
- `scripts/dtc/dt-check-style --mode=strict` on the binding: clean; binding
  YAML parses; `rst2html --halt=warning` on `Documentation/hwmon/rb-spi-ts.rst`
  clean.
- Exact upstream series applied to torvalds master `a79543c10b20` (7.5 merge
  window; hwmon subtree = hwmon-for-v7.5-rc1/hwmon-next): driver compiled
  cleanly and was built into a booting RAM kernel (`7.4.0-rbspi75+`).
- OpenWrt 6.18 reworked carry built cleanly into snapshot initramfs; both
  OpenWrt 6.18 and exact upstream 7.5/hwmon-next test images booted in RAM
  with positive and negative-control DTB variants (results below).
- `make dt_binding_check` with dtschema 2026.12 (`DT_SCHEMA_FILES` for the
  new binding): clean; direct `dt-doc-validate`, `yamllint`,
  `dt-check-style` and `dt-validate` on binding/example also clean. (The
  base snapshot's unrelated `soc/qcom/qcom,eud.yaml` emits a parse-ignore
  warning during the full schema build.)
- 32-bit ARM cross-build with `W=1` (OpenWrt GCC 15.3) for driver built-in
  and as a module (`=y` and `=m`): no warnings; `sparse 0.6.5-rc1` with
  `C=1` (built-in and module) and `C=2` (built-in): no warnings. Logs are
  in private `tmp/rb-spi-test/`.
- Cover letter and generated-content/AI-assistance disclosure added:
  `patches/linux-0000-cover-letter-hwmon-add-mikrotik-rb-spi-ts.patch`;
  commit messages also disclose AI assistance and explicit untested items.

Earlier revision static/build checks:

- `checkpatch --strict` clean on the earlier patches; `dt-validate` on the
  build DTB had no sensor diagnostics; OpenWrt snapshot build completed with
  `CONFIG_HWMON=y`, `CONFIG_SENSORS_RB_SPI_TS=y` (RAM-validated initramfs
  8,787,060 bytes, sha256
  `da82d64bad88217fbbbf43c4bc9cbe6c34e424adaee0e642b77bd7c6516685c1`).

## RAM validation (2026-12-25, current revision, netbooted RAM only, no flash writes)

Full procedure, measurement table and raw log paths:
`docs/rb-spi-ts-ram-test-plan.md`. Seven RAM boots (2 positive, 2 negative
control, 3 probe-validation negative DTBs); RouterOS restored after every
run with `boot-device=nand-if-fail-then-ethernet` verified. No flash
writes.

- **OpenWrt 6.18 positive** (`patches/openwrt-0003-*` carry built from
  current target patch, sha256 `d9033f637a50…`): `spi0.1` bound to
  `rb-spi-ts`, `hwmon0` `rb_spi_ts`; `in0_label=VAUX`,
  `in0_input=50435..50463` mV; `temp1_label=board`,
  `temp1_input=11665..13110` m°C; no `in1_*`/VBATT attribute; 20/20 read
  cycles, 0 errors; all six MTD hashes unchanged before/after (immutable
  `Qualcomm` `a64902db…`, `hard_config` `62e4a4e9…`, `dtb_config`
  `3abe3819…`); GPIO45/GPIO12 high; watchdog active 30 s, `/tmp/boot-ok`,
  USB logs captured from `rc.local`. RouterOS health before 50.4 V / 15 °C,
  after 50.4 V / 14 °C; raw ≈3668–3670; implied LSB 13719–13754 µV/LSB
  contains 13750.
- **OpenWrt 6.18 negative** (`0d93d6a18464…`): no `spi0.1`/`rb_spi_ts`
  hwmon (only `ath10k_hwmon`), 20 cycles no driver; six MTD hashes
  unchanged; GPIO45 high; harness pass.
- **Upstream 7.5 merge-window/hwmon-next positive** (torvalds master
  `a79543c10b20`/hwmon-for-v7.5-rc1, built 2026-12-25, uname
  `7.4.0-rbspi75+` #2, sha256 `c12118d4eb58…`): `spi0.1` probe return 0;
  `hwmon0` `rb_spi_ts`; `in0_label=VAUX`, `in0_input=50504..50531` mV;
  `temp1_label=board`, `temp1_input=13110..14555` m°C; no `in1_*`; 20/20
  reads, 0 errors; three test DTS partitions hashed unchanged (`Qualcomm`
  matched); GPIO45/GPIO12 high; watchdog active 30 s; early `/init` USB logs
  captured. RouterOS health before 50.4–50.5 V / 19 °C, after 50.4 V /
  15 °C; raw ≈3673–3675; implied LSB 13701–13763 µV/LSB contains 13750.
- **Upstream 7.5 negative** (`266983bcbb21…`): no `spi0.1`/`rb_spi_ts`
  hwmon; 20 cycles no driver; MTD unchanged; GPIO45 high; harness pass.
- **Probe-validation negative DTBs (OpenWrt 6.18):**
  - `spi-max-frequency = <3000000>` (`1fe46ae3b382…`): dmesg
    `rb-spi-ts spi0.1: error -EINVAL: unsupported SPI frequency 3000000 Hz`
    / `probe with driver rb-spi-ts failed with error -22`; no
    `rb_spi_ts` hwmon; 20 cycles no driver; six MTD hashes unchanged;
    GPIO45 high.
  - missing `spi-max-frequency` (`2d949009413a…`): rejected with
    `unsupported SPI frequency 50000000 Hz` (SPI core resolved to
    controller max 50 MHz) / probe failed -22; no `rb_spi_ts` hwmon; MTD
    hashes unchanged; GPIO45 high.
  - missing `mikrotik,vaux-lsb-microvolt` (`5b68be62ee2e…`): rejected with
    `missing mikrotik,vaux-lsb-microvolt` / probe failed -22; no
    `rb_spi_ts` hwmon; six MTD hashes unchanged; GPIO45 high.

## RAM validation (2026-12-24, pre-follow-up revision, historical)

Note: these runs used the revision that exposed `in0_input` (VBATT) and
`in1_input` (VAUX) and are superseded by the 2026-12-25 current-revision
results above; retained for history.

Full plan and results: `docs/rb-spi-ts-ram-test-plan.md`. Four RAM boots
(job logs under private `tmp/rb-spi-test/`):

- **OpenWrt 6.18 functional positive** (`patches/openwrt-0003-*` carry,
  sha256 `d7ca8a229ca2…`): `spi0.1` bound to `rb-spi-ts`, `hwmon0` name
  `rb_spi_ts`, labels `VBATT`/`VAUX`/`board`, `in0_input=0` mV,
  `in1_input=50490..50504` mV (RouterOS 50.4–50.5 V),
  `temp1_input=10220..13110` m°C (RouterOS 12–13 °C around the run);
  20/20 read cycles, no errors; all six MTD hashes unchanged before/after
  (immutable `Qualcomm` `a64902db…`, `hard_config` `62e4a4e9…`,
  `dtb_config` `3abe3819…`); GPIO45/GPIO12 idled high; watchdog active
  30 s, `watchdog-pet` running, `/tmp/boot-ok` present; USB `init-boot.log`
  and `kernel-live.log` captured from `rc.local` after kmodloader.
- **OpenWrt 6.18 negative control** (DTB without sensor node, GPIO45 hog;
  sha256 `31e858c0df97…`): no `spi0.1`/`rb_spi_ts`, only `ath10k_hwmon`;
  MTD hashes unchanged; GPIO45 high; watchdog/USB log harness pass.
- **Exact upstream 7.5 merge-window/hwmon-next positive** (torvalds master
  `a79543c10b20` = `7.4.0-rbspi75+`, hwmon-for-v7.5-rc1/hwmon-next;
  sha256 `2267370ef99f…`): driver probe `rb_spi_ts_driver_init` and
  `spi0.1` probe return 0; labels/in0=0/in1=50545..50573 mV/
  temp1=11665..14555 m°C; 20/20 reads; three test DTS partitions hashed
  unchanged (`Qualcomm` matched); GPIO45/GPIO12 high; watchdog active
  30 s; early `/init` USB `init-boot.log` captured.
- **Upstream 7.5 negative control** (DTB without sensor node, GPIO45 hog;
  sha256 `ca2bbf4f50c5…`): no `spi0.1`/`rb_spi_ts`; MTD hashes unchanged;
  GPIO45 high; harness pass.
- Note: v7.5-rc1 tag was not yet published on 2026-12-24; the upstream
  test used torvalds master at the 7.5 merge window (commit `a79543c10b20`)
  whose hwmon subtree matches hwmon-next/hwmon-for-v7.5-rc1. RouterOS was
  restored after every run with `boot-device=nand-if-fail-then-ethernet`.

## Earlier RAM validation (2026-12-24, earlier revision, netbooted initramfs, no flash writes)

Note: this run used the earlier revision with `in1_input`/`in2_input` and
`mikrotik,vaux-scale`; it is kept for history.

Final positive run (`final-run.txt`, private):

- `/sys/bus/spi/devices/spi0.1` bound to `rb-spi-ts`; `spi0.0` bound to
  `spi-nor`; hwmon `hwmon0` name `rb_spi_ts`.
- `in1_input = 0` (VBATT unconnected), `in2_input = 50448..50476` mV
  (50.4–50.5 V, matching RouterOS `/system health` 50.4–50.5 V),
  `temp1_input = 10220..11665` m°C (10.2–11.7 °C) while RouterOS health
  read 12–13 °C at the final restore (raw ±1 LSB ≈1.4 °C; RouterOS
  applies a hysteresis filter).
- 20 consecutive hwmon read cycles (3 attributes each) produced stable
  values; no SPI/hwmon errors in dmesg (only the normal
  `spi_qup`/`spi-nor` init lines).
- MTD hashes before and after the 20 hwmon cycles were byte-identical for
  all six partitions; immutable partitions matched the Phase 1 dump
  (`Qualcomm` `a64902db…`, `hard_config` `62e4a4e9…`, `dtb_config`
  `3abe3819…`).
- `/sys/kernel/debug/gpio` showed GPIO45 (CS1) `out high` while idle;
  no GPIO45 hog node remains in the sensor DTS (SPI core owns CS1).

Negative control (same image with a DTB variant that removes `spi-ts@1`,
restores single `cs-gpios = <&tlmm 12 GPIO_ACTIVE_LOW>` and the GPIO45
output-high hog):

- No `spi0.1` device and no `rb_spi_ts` hwmon; only `ath10k_hwmon`.
- MTD hashes before/after unchanged and immutable hashes equal to the
  positive run; GPIO45 `out high`; no SPI errors in dmesg.

After both runs the router was rebooted back to NAND RouterOS; RouterBOOT
`boot-device` returned to `nand-if-fail-then-ethernet`, `/system health`
read 50.4 V / 12 C, and no flash writes were performed.

## Upstreaming status

The Linux driver + binding series was rebased/reworked under
`patches/linux-0001-*` and `patches/linux-0002-*` with the maintainer-style
review fixes applied and the cover letter/disclosure prepared; posting to
the hwmon/DT lists remains after the 7.5-rc1 window (target 7.6).
`docs/rb-spi-ts-upstream-scouting.md` records the current Linux
7.5/`hwmon-next` picture, review procedures, review findings and validation
plan; `docs/rb-spi-ts-ram-test-plan.md` records the RAM validation plan and
results. The OpenWrt 6.18 carry and exact upstream 7.5 merge-window/
hwmon-next test kernel were compiled and RAM-tested positive/negative with
the USB logging/watchdog harness, without flash writes (pre-follow-up
revision). `dt_binding_check` (dtschema 2026.12), sparse (`C=1`/`C=2`),
`W=1` ARM builds (built-in and module), checkpatch, `dt-check-style`/
yamllint, `dt-validate` (example and negative frequency diagnostics) and
`rst2html` checks are clean for the current files; the cover letter with
base commit, testing evidence, clean-room provenance and generated-content
disclosure is in
`patches/linux-0000-cover-letter-hwmon-add-mikrotik-rb-spi-ts.patch`.
Maintainer-style reviews of the prepared submission are recorded in
`docs/rb-spi-ts-submission-review.md` (first round and second round:
changes requested before posting). The 2026-12-25 fix passes resolved the
SPI validation issues (mode/controller and `spi-max-frequency`), dropped
the VBATT/in0 channel and hardcoded scaling (2.3), added the IIO
`ti-tsc2046` rationale and VAUX calibration-provenance comparison, and
addressed binding/driver/documentation nits. Current-revision RAM
revalidation (positive/negative, paired RouterOS health/VAUX comparison
and probe-rejection negative DTBs) completed on 2026-12-25; the
post-7.5-rc1/current `hwmon-next` rebase and cover-letter regeneration
remain pending before posting. Posting after the 7.5-rc1 window (target
7.6) remains. The OpenWrt board PR remains independent: `openwrt-0001`
carries the GPIO45 hog until `openwrt-0003` (driver carry) is applied.
