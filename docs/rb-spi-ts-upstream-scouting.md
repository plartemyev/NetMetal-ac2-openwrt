# RB SPI sensor upstream scouting and maintainer-style review (2026-12-24)

Scope: prepare submission of the `rb-spi-ts` hwmon driver and DT binding
upstream, record the current hwmon/SPI/DT picture and review procedures, and
capture the maintainer-style review of our series. Relevant upstream reference
files fetched for this review are kept in the gitignored `tmp/upstream/` and
`tmp/review/`.

## Summary decisions

- The initial series was **not submittable as-is**: it targeted the OpenWrt
  6.18 kernel, while upstream was at Linux 7.4 with the 7.5 merge window open
  (7.5-rc1 not yet tagged), and patch 2 did not apply to the current 7.5
  `Kconfig`/`Makefile` context. The reworked series now applies cleanly to
  the current 7.5 snapshot, compiles, and passed both OpenWrt 6.18 and exact
  7.5 merge-window/hwmon-next RAM tests.
- Target the next cycle (7.6) on `hwmon-next` / post-7.5-rc1. Do not base the
  upstream series on the OpenWrt 6.18 tree; regenerate with a cover letter,
  `base-commit:`, testing statement and tool-generated-content disclosure.
- The protocol/framing/temperature formula are verified and consistent with
  `docs/rb-spi-ts-behavior-spec.md`; the driver uses the modern hwmon info API.
  The review work items (rebase, documentation, channel ABI, DT hardware
  modelling and current kernel idioms) are applied in the reworked series.
- The key design questions addressed in the reworked series are: why a
  separate hwmon driver rather than extending `ads7846` (which already has
  hwmon support), and how to model the board voltage divider/reference in DT
  without an opaque derived `scale` property. Both are explained in the
  commit messages, binding and cover letter.

## Current upstream state and maintainers

- Linux 7.4 released 2026-12-20; 7.5 merge window open; `hwmon-for-v7.5-rc1`
  merged 2026-12-22.
- hwmon: Guenter Roeck `<linux@roeck-us.net>`, `linux-hwmon@vger.kernel.org`;
  tree `git://git.kernel.org/pub/scm/linux/kernel/git/groeck/linux-staging.git`
  branches `hwmon`/`hwmon-next`. (Jean Delvare is no longer listed for
  HARDWARE MONITORING in current `MAINTAINERS`.)
- DT: Rob Herring, Krzysztof Kozlowski, Conor Dooley,
  `devicetree@vger.kernel.org`.
- SPI: Mark Brown, `linux-spi@vger.kernel.org`. This series touches neither
  SPI core nor SPI bindings, so `get_maintainer.pl` does not request linux-spi;
  do not spam it.
- Current hwmon 7.5 activity includes new drivers, removal of unused and
  platform-data-based drivers, 64-bit time conversions, PM macro cleanups,
  compiler lock-context annotations, and conversion of legacy SPI hwmon
  drivers (`ads7871`) to the info API with proper SPI serialization.

## Upstream direction and idioms to follow/avoid

- **Hwmon documentation:** new drivers must add
  `Documentation/hwmon/<driver>.rst` and an `index.rst` entry, and MAINTAINERS
  must cover the doc, binding and driver. Our series has no hwmon doc.
- **Hwmon registration:** only `devm_hwmon_device_register_with_info()` /
  `hwmon_device_register_with_info()`; all other registration functions are
  deprecated. Our driver already uses the info API.
- **Channel numbering:** `Documentation/hwmon/sysfs-interface.rst` states
  voltage numbering starts at 0 (“except for voltages which start from 0”).
  The hidden `in0` placeholder to preserve vendor `in1`/`in2` numbering must
  be removed; standard labels can be used for names, not a fake hidden
  channel. The final series exposes `in0` = VAUX and `temp1` = board; the
  earlier recommendation to also expose VBATT as `in0` was superseded by the
  2026-12-25 submission-review follow-up.
- **Hwmon core serializes sysfs callbacks:** `hwmon_attr_show()`/
  `hwmon_attr_store()` and thermal callbacks take `hwdev->lock`. A private
  mutex in a pure hwmon driver with no other access path is redundant; use
  `hwmon_lock()`/`guard()` only for extra paths (IRQ, debugfs, extra attrs).
- **Type-aware allocations:** `coding-style.rst` prefers `kmalloc_obj(*p)`
  and `memory-allocation.rst` notes type-aware helpers since 7.0 and majority
  use since 7.2. Current hwmon uses `devm_kzalloc_obj()` widely (new 7.5
  driver `razer_pwm_pc_fan_controller` uses it). `devm_kzalloc_obj` does not
  exist in 6.18, so the upstream series and OpenWrt carry will diverge if the
  carry stays on 6.18.
- **Device properties:** use `device_property_read_u32_array()` /
  `device_property_present()` and `dev_err_probe()`; avoid `dev_of_node()` +
  `of_property_read_*()` and `linux/of.h`. Do not treat malformed properties
  as absent.
- **Locking/cleanup:** `guard()`/`scoped_guard()` are common in modern hwmon
  (`starfive-pwm-fan`, `razer`, `npcm750-pwm-fan` lock annotations). Here the
  private mutex can simply be dropped.
- **SPI:** buffers must be DMA-safe heap buffers, not stack/static; on
  non-coherent DMA controllers isolate each transfer buffer in its own cache
  line (`____cacheline_aligned`, see `ads7846`/`ads7871`). Our `__aligned(4)`
  buffers share a struct/cache line with scale fields. `spi_sync_transfer()`
  is the normal single-transfer helper. Recent SPI patches focus on
  controller refactors and DMA-unsafe stack buffers. SPI core strips the
  vendor prefix for `spi:` modaliases and warns/breaks autoload without a
  matching `spi_device_id` (keep stripped `"rb-spi-ts"` for compatible
  `mikrotik,rb-spi-ts`).

## Existing `ads7846` driver (critical review question)

Mainline `drivers/input/touchscreen/ads7846.c` already has hwmon support under
`IS_ENABLED(CONFIG_HWMON)`: raw `temp0`/`temp1`, `in0_input` = vaux,
`in1_input` = vbatt with vref scaling, using deprecated
`devm_hwmon_device_register_with_groups()`. Its probe requires a nonzero
`spi->irq`, a mandatory `pendown` GPIO, a `vcc` regulator and always creates
an input device. It is actively maintained (Nov 2026 series dropped platform
data and converted to `devm_kzalloc_obj`/`guard`/device properties).

A separate driver is defensible: the RouterBOARD sensor node is sensor-only
with no touchscreen/IRQ/pendown/regulator and needs differential temperature
plus board divider scaling; extending `ads7846` would mix sensor-only hwmon
semantics into the touchscreen driver and risk its existing ABI. However,
hwmon submission rules explicitly say to check for an existing driver, so the
cover letter, commit messages and binding must explicitly explain this choice
and why no `ti,ads7846`/`ti,tsc2046` fallback is added (existing `ads7846`
cannot probe/operate this node correctly). Be prepared for maintainers to ask
whether `ads7846` should be extended instead.

## DT binding direction

- Binding must be a separate patch (`dt-bindings: hwmon: ...`), dual-licensed
  `(GPL-2.0-only OR BSD-2-Clause)`, pass `make dt_binding_check`, and the
  example must pass the new `scripts/dtc/dt-check-style --mode=strict`
  requirement (our current example passes `dt-check-style --mode=strict`, but
  `dt_binding_check` was not run locally because dtschema is absent).
- Drop unprefixed legacy compatibles `rb-spi-ts`/`rb2011-spi-ts` from a new
  binding; use only vendor-prefixed `mikrotik,rb-spi-ts` unless a verified,
  documented legacy/variant user exists. `rb2011-spi-ts` is unverified and
  hidden dividers are unknown. Keep only the stripped `spi_device_id` for
  `mikrotik,rb-spi-ts`.
- Use a generic class node name in examples (`sensor@1`/`adc@1`), not
  `spi-ts@1`; node names are not ABI.
- Rework `mikrotik,vbatt-scale`/`vaux-scale`: they currently describe driver
  arithmetic rather than hardware, have no unit suffix, default `1/1` which
  reports raw ADC counts as millivolts, accept `<0 0>` in schema, and encode
  `55/4` inferred from RouterOS `/system health` display rather than a
  measured schematic divider. Model the actual divider/reference (current
  accepted precedents: `maxim,max20730`, `pmbus/isil,isl68137`,
  `pmbus/mps,mpq8785` divider ratio, `pmbus/adi,max20830` feedback resistor
  ohms), or use a unit-suffixed constrained calibration property with no
  misleading default; drop speculative `vbatt-scale` if no board uses it.
- Binding commit message must explain compatible choices and lack of TI
  fallback.

## Maintainer-style review of our series

Artifacts reviewed: `patches/linux-0001-*`,
`patches/linux-0002-*`, `docs/rb-spi-ts-behavior-spec.md`,
`docs/rb-spi-ts-cleanroom-implementation.md`, plus current upstream reference
files. A subagent performed the review as hwmon/DT/SPI maintainers using the
same upstream checks and criteria; findings were cross-checked locally.

Verdict: **Changes Requested; not ready for v1.**

### Blocking issues

1. **Does not apply to current upstream.** Patch 1 applies to current
   MAINTAINERS with a large offset; patch 2 fails on current 7.5
   `drivers/hwmon/Kconfig` and `Makefile` (`SENSORS_SA67MCU` removed;
   `SENSORS_RASPBERRYPI_PMIC` and `SENSORS_RAZER_PWM_PC_FAN_CONTROLLER` were
   inserted between old context lines). Rebase onto `hwmon-next`/7.5-rc1 and
   insert `SENSORS_RB_SPI_TS` alphabetically after RAZER and before
   SBTSI/SL28CPLD.
2. **Missing `Documentation/hwmon/rb-spi-ts.rst`, `index.rst` entry, and
   `F: Documentation/hwmon/rb-spi-ts.rst` in MAINTAINERS.**
3. **Hidden `in0` placeholder violates voltage channel numbering.** Use
   `in0_input` = VBATT, `in1_input` = VAUX, remove the visibility hack, and
   validate `attr`/channel in the read callback.
4. **Unprefixed/unverified compatibles** (`rb-spi-ts`, `rb2011-spi-ts`) in
   binding/driver; remove them. Keep stripped `spi_device_id` for SPI
   registration/autoload. Use generic example node name `sensor@1`.
5. **Scale property design** as described above; propagate malformed DT
   property errors; validate denominator/bounds/overflow on 32-bit.
6. **Missing `ads7846` rationale** in cover letter/changelog/binding.
7. **Missing cover letter/base-commit/testing statement/tool-generated-content
   disclosure.**

### Major driver issues

- Remove redundant private mutex (`hwmon_attr_show` already holds
  `hwdev->lock`).
- `tx`/`rx` `__aligned(4)` inside the private struct are not cacheline
  isolated for DMA on non-coherent controllers; use separate
  cacheline-aligned heap buffers, preserving zero padding and no stack.
- Use `devm_kzalloc_obj()`, `device_property_read_u32_array()` with
  `device_property_present()`, `dev_err_probe()`; drop `dev_of_node`/`of.h`.
- Invalid `0xffff` sample currently maps to 0, yielding 0 mV or -273°C
  temperature; return `-EIO`/`-ENODATA` (or explicitly document/handle it).
- Validate/enforce SPI mode 0 and 8-bit words; document/handle full-duplex
  assumption; consider `spi_sync_transfer()`.
- Document magic temperature constants (`1445`, `-273000`), rounding, and
  overflow bounds; document VBATT unconnected behavior.

### Check results and corrections

- Current `checkpatch.pl --strict` on patch input: patch 1 clean; patch 2 only
  the expected standalone MAINTAINERS heuristic (MAINTAINERS is in patch 1).
- Current `dt-check-style --mode=strict` on extracted binding YAML: clean.
- Passing patch files as positional arguments to checkpatch can produce
  false trailing-whitespace reports on context lines; pipe through stdin or
  check in a tree.
- Correction to an earlier note: patch 2’s folded `Subject:` header is valid
  RFC 2822 folding and `git mailinfo` recovers the full 62-character subject;
  it is not a defect.

## Review and submission procedures (2026)

- Use `scripts/get_maintainer.pl`: patch 1 → Guenter Roeck, Rob Herring,
  Krzysztof Kozlowski, Conor Dooley, `linux-hwmon@vger.kernel.org`,
  `devicetree@vger.kernel.org`; patch 2 → Guenter Roeck and linux-hwmon.
  Current `submitting-patches.rst` uses subsystem lists rather than
  `linux-kernel` by default.
- DT maintainers process bindings via Patchwork
  (`Documentation/process/maintainer-devicetree.rst`): New → Needs ACK by DT
  → Reviewed/Acked or changes requested; binding patch is applied by the
  subsystem maintainer (hwmon), not DT tree. Ping on IRC or drop tags with
  explanation on resend when needed.
- Use `b4`/`git format-patch --base=auto --cover-letter`; include `base-commit:`
  from an official tree, version changelog and lore links for v2+; wait at
  least a week before pinging, longer during merge window.
- `Documentation/process/coding-assistants.rst`: AI agents must not add
  `Signed-off-by`; human submitter certifies DCO, reviews all code and takes
  responsibility. `Documentation/process/generated-content.rst`: disclose
  tool use in cover letter/changelog (tools, prompts/summary, affected
  portions, testing/tools); maintainers may reject/apply extra scrutiny or
  lower priority. No `Assisted-by` tag is required/defined now.
- Pre-submission checks: `checkpatch --strict`, `make dt_binding_check`,
  `dt-check-style --mode=strict`, `W=1`/sparse build of the driver as `=y`/
  `=m` (ideally 32-bit ARM cross-compile), htmldocs for new `.rst`, plus
  hardware runtime evidence on the exact submitted code; state untested items
  explicitly. Expect Sashiko automated review comments on the list.
- Protocol/framing/offsets/temperature formula were confirmed correct in the
  review; driver uses info API, devres, no non-standard attrs, no runtime error
  logging, and hwmon name `rb_spi_ts` avoids invalid hyphen characters.

## Hardware validation plan for the rebased series

Two levels are possible; both use the proven netboot/RAM-boot workflow and
write no flash:

1. **Functional RAM test via OpenWrt 6.18 initramfs (fast, proven):** port the
   rebased driver behavior into the OpenWrt carry (in0/in1 channel layout, new
   DT binding/compatible/node name, cacheline buffers, device property parsing,
   invalid-sample errors, SPI mode checks; adapt `devm_kzalloc_obj` for 6.18
   only in the carry). Rebuild the initramfs with `CONFIG_SENSORS_RB_SPI_TS=y`,
   add `sensor@1` with the new scale property in the board DTS, netboot, and
   repeat the 20-cycle hwmon read + MTD hash + GPIO45 idle checks and negative
   control. This validates functional/hardware behavior and new ABI naming,
   but not the exact 7.5 API build.
2. **Exact upstream 7.5-rc1/hwmon-next RAM test (strongest, more setup):**
   build a mainline 7.5-rc1 kernel with the rebased hwmon driver + board
   DTS/upstream IPQ4019 support, embed a minimal initramfs (serial console or
   init script printing `/sys/class/hwmon/...` and MTD hashes), append DTB
   as required for RouterBOOT netboot, and load via BOOTP/TFTP with
   `boot-device=try-ethernet-once-then-nand`. No flash writes; restore
   `boot-device=nand-if-fail-then-ethernet` afterward. Mainline board support
   and DTB/initramfs packaging are the nontrivial parts; compile-test exact
   upstream patch on the 7.5/hwmon-next tree is mandatory regardless.

## Fix/rebase status (2026-12-24)

Note: the channel layout and VBATT statements in this section are superseded
by the 2026-12-25 submission-review follow-up below (VBATT/in0 removed, VAUX
is now `in0`).

Applied to `patches/linux-0001-*` and `patches/linux-0002-*`:

- Rebased onto current Linux 7.5 `Kconfig`/`Makefile`/`index.rst`/`MAINTAINERS`
  context; `SENSORS_RB_SPI_TS` placed alphabetically after RAZER before
  SBTSI/SL28CPLD; binding and driver split cleanly (binding + MAINTAINERS
  binding entry in patch 1; driver, hwmon doc/index, Kconfig/Makefile and
  MAINTAINERS doc/driver entries in patch 2).
- Added `Documentation/hwmon/rb-spi-ts.rst`, `index.rst` entry, MAINTAINERS
  doc/driver paths; commit messages include ads7846 rationale, clean-room
  provenance, scaling provenance and explicit testing/untested status.
- Replaced hidden `in0` placeholder with standard `in0`/`in1` voltage
  channels + standard labels (`in0`=VBATT, `in1`=VAUX, `temp1`=board);
  validated attr/channel in read/read_string.
- Reduced compatible to vendor-prefixed `mikrotik,rb-spi-ts` only; removed
  unprefixed/unverified compatibles and kept stripped `spi_device_id`
  `"rb-spi-ts"`; generic `sensor@1` example node name; no TI fallback.
- Replaced speculative rational scale properties with required unit-bearing
  `mikrotik,vaux-lsb-microvolt` (13750 µV/LSB on NetMetal ac²; provenance
  documented); VBATT uses ADS7846 internal 2.5 V reference + 4:1 divider;
  rejected malformed/missing property with `dev_err_probe()`.
- Driver rework: no private mutex (hwmon core serializes), separate
  cacheline-sized DMA-safe SPI buffers, `spi_sync_transfer()`,
  `devm_kzalloc_obj()`, `device_property_*()`, `-ENODATA` for `0xffff`
  samples, named temperature constants, SPI mode 0/8-bit validation and
  half-duplex rejection.
- Static checks on the reworked series: both patches pass current
  `checkpatch.pl --strict` via stdin; binding passes `dt-check-style
  --mode=strict` and YAML parse; hwmon RST validates with `rst2html
  --halt=warning`; `git am` clean against the current-context snapshot.
- OpenWrt 6.18 carry synced and rebuilt (`patches/openwrt-0003-*`, driver
  adapted to 6.18 with `devm_kzalloc()`, DTS `sensor@1` +
  `mikrotik,vaux-lsb-microvolt = <13750>`); exact upstream series applied to
  torvalds master `a79543c` (7.5 merge window; hwmon subtree =
  hwmon-for-v7.5-rc1/hwmon-next) and compiled/built into a RAM kernel
  (`7.4.0-rbspi75+`).
- RAM hardware validation executed (positive + negative control for both
  kernels, USB logging + watchdog routines reused from the Linux 7.4 test):
  all four boots passed; values/hashes/watchdog/GPIO/dmesg evidence recorded
  in `docs/rb-spi-ts-ram-test-plan.md`. No flash writes; RouterOS restored
  with `boot-device=nand-if-fail-then-ethernet`.

- `make dt_binding_check` completed with dtschema 2026.12 and
  `DT_SCHEMA_FILES=Documentation/devicetree/bindings/hwmon/mikrotik,rb-spi-ts.yaml`:
  binding doc validation, yamllint, `dt-check-style`, example extraction and
  `dt-validate` on the example all clean; direct checks also exit 0. (The
  base snapshot emits an unrelated parse-ignore warning for
  `soc/qcom/qcom,eud.yaml` while building the full schema.)
- `sparse 0.6.5-rc1` on the 7.5 tree: `C=1` built-in and module, `C=2`
  built-in, all without warnings; `W=1` 32-bit ARM cross-build (OpenWrt GCC
  15.3) built-in and `=m` module without warnings. Logs are in private
  `tmp/rb-spi-test/`.
- Cover letter generated in git format-patch form with **base commit
  `a79543c10b2022bbe6bc557a4c2f945f3b959e9e`** (torvalds/linux master at
  the 7.5 merge window; hwmon subtree = hwmon-for-v7.5-rc1):
  `patches/linux-0000-cover-letter-hwmon-add-mikrotik-rb-spi-ts.patch`.
  It includes the ads7846 rationale, scaling provenance, static and RAM
  hardware evidence, explicit untested items, clean-room provenance and
  the `Documentation/process/generated-content.rst` AI-assistance disclosure
  (tools, prompt summary, affected content, testing tools). Both patch
  commit messages also disclose AI-assistance and untested items; the
  human `Signed-off-by` is retained and no `Assisted-by` tag is added.

A further maintainer-style review of the prepared submission
(`docs/rb-spi-ts-submission-review.md`) returned **changes requested**:
rebase onto the post-7.5-rc1/`hwmon-next` posting base and regenerate the
cover letter; reject all unsupported SPI mode bits and
`SPI_CONTROLLER_NO_RX`/`NO_TX` controller flags; and justify/measure the
currently hardcoded, unverified VBATT 2.5 V/4:1 scaling (or make it a DT
property or drop `in0` until verified). The report also lists non-blocking
nits, supporting-doc inconsistencies and likely maintainer questions.

## Submission-review follow-up (2026-12-25)

Work on `docs/rb-spi-ts-submission-review.md`:

- **2.2 (SPI mode/controller validation) resolved:** the driver rejects
  every `spi->mode` bit except `SPI_CS_HIGH` (including `SPI_NO_TX`,
  `SPI_NO_RX`, DUAL/QUAD/OCTAL, `SPI_CS_WORD`, `SPI_LOOP`) and rejects
  controllers with `SPI_CONTROLLER_HALF_DUPLEX`, `SPI_CONTROLLER_NO_RX` or
  `SPI_CONTROLLER_NO_TX`. The binding constrains `spi-tx-bus-width` and
  `spi-rx-bus-width` to 1 and forbids `spi-lsb-first`.
- **2.3 (VBATT scaling) resolved per the review resolution note:** the
  `in0`/VBATT channel and its hardcoded 2.5 V/4:1 scaling were dropped. The
  driver exposes only `in0` = VAUX (required `mikrotik,vaux-lsb-microvolt`)
  and `temp1` = board temperature. Binding, hwmon doc, commit messages,
  cover letter, OpenWrt carry and supporting behavior-spec/implementation
  docs were updated.
- **Non-blocking nits addressed:** direct `<linux/math.h>` include,
  temperature-constant comment, DT property parsed before allocations,
  `MODULE_AUTHOR`, `static_assert(SMP_CACHE_BYTES >= RB_SPI_TS_FRAME_LEN)`,
  LSB-max schema cross-reference, consistent ADS7846/TSC2046 wording,
  binding wording/constraints, hwmon RST code markup/module/compatible text,
  `make htmldocs SPHINXDIRS=hwmon`, and cover-letter accuracy/disclosure
  wording.
- **Static checks re-run clean** on the `a79543c` base: checkpatch strict
  (both patches), `dt_binding_check`/`dt-doc-validate`/`yamllint`/
  `dt-check-style`/`dt-validate` on the new binding, `rst2html --strict`,
  `htmldocs`, sparse `C=1` (built-in and module) and `C=2` built-in, `W=1`
  32-bit ARM built-in/module builds, and the OpenWrt 6.18 carry `W=1`
  compile.
- **2.1 (post-7.5-rc1 base) remains open:** torvalds master is still
  `a79543c10b20` and `hwmon-next` still `cc857992480e` as of 2026-12-25.
  The posting-time rebase, static-check rerun and
  `git format-patch --base=auto --cover-letter` regeneration are pending.
- **Hardware RAM revalidation:** the 2026-12-24 RAM evidence in
  `docs/rb-spi-ts-ram-test-plan.md` was from the pre-follow-up revision
  that exposed VBATT (`in0`=VBATT, `in1`=VAUX); current-revision
  revalidation was completed on 2026-12-25 (see below).

## Second review round follow-up (2026-12-25)

A second read-only subagent review (sashiko-kernel-review methodology plus
maintainer-style hwmon/DT/SPI review) confirmed 2.2/2.3 fixed and raised:
B1 (pending RAM revalidation/old-ABI evidence), B2 (base still merge-window
snapshot), I1 (unconstrained `spi-max-frequency`), N1 (stale behavior-spec
numbers), N2 (patch 2 temperature wording), N3 (test-tree divergence), plus
the IIO `ti-tsc2046` rationale and VAUX calibration-provenance questions.

- **I1 resolved:** binding requires `spi-max-frequency` with `maximum:
  2500000` (ADS7846/TSC2046 maximum; boards use 1 MHz); driver rejects
  missing or above-2.5-MHz clocks. hwmon doc, OpenWrt 6.18 carry and test
  plan are synced; `dt-validate` reports required/maximum diagnostics for
  negative DTS variants with missing/3 MHz frequency.
- **N1/N2/N3 resolved:** behavior spec distinguishes earlier/current
  revisions and corrects temperature wording; patch 2 commit message uses
  per-run ranges; test tree/final-files/OpenWrt 6.18 tree synced to the
  final patches; IIO ti-tsc2046 rationale added to cover letter and patch 2.
- **VAUX provenance measured (2026-12-25):** `docs/rb-spi-ts-ram-test-plan.md`
  recorded 5 RouterOS `/system health` samples before and after each RAM
  boot (0.1 V display resolution → ±0.05 V rounding), compared with the 20
  hwmon VAUX cycles (OpenWrt 50435–50463 mV / upstream 50504–50531 mV),
  and computed implied LSB intervals 13719–13754 and 13701–13763 µV/LSB
  (both contain 13750) from raw counts ≈3668–3675. No mainline
  `-lsb-microvolt` precedent found; binding/doc/cover letter state the
  calibration derivation and uncertainty.
- **B1 resolved (2026-12-25):** current-revision RAM validation passed:
  OpenWrt 6.18 and exact upstream 7.5/hwmon-next positives (in0=VAUX,
  temp1=board, no in1/VBATT, 20/20 reads), negatives without sensor node
  (no rb_spi_ts hwmon), and probe-rejection negatives (3 MHz /
  missing `spi-max-frequency` / missing `mikrotik,vaux-lsb-microvolt`
  failed probe with expected diagnostics, no hwmon); MTD hashes unchanged
  and GPIO45 high in all seven runs. Cover letter and patch 2 commit
  message updated with current-revision evidence.
- **Static checks rerun clean** on `a79543c10b20`: checkpatch strict,
  `dt_binding_check`, `dt-doc-validate`, `yamllint`, `dt-check-style`,
  `dt-validate` (example + negative frequency diagnostics), `rst2html`,
  `htmldocs SPHINXDIRS=hwmon`, sparse C=1 built-in/module and C=2 built-in,
  W=1 ARM built-in/module and OpenWrt 6.18 W=1 compile.
- **B2 remains open:** post-7.5-rc1 base rebase, final cover-letter/base
  regeneration and static-check rerun on the new base.

Remaining: rebase onto the current `hwmon-next`/7.5-rc1-or-later base,
regenerate the cover letter (`git format-patch --base=auto --cover-letter`)
and rerun static checks; then post after the 7.5-rc1 window (target 7.6) to
the hwmon/DT recipients from `get_maintainer.pl`.

## Next steps

1. Rebase/regenerate on the posting base (`git format-patch --base=auto
   --cover-letter`), rerun static checks and update the cover letter
   `base-commit:`/results.
2. Post the prepared series after 7.5-rc1 (target 7.6); handle maintainer
   review and automated review comments; keep hardware evidence tied to the
   exact submitted revision.
