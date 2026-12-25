# Maintainer-style review of the prepared rb-spi-ts submission (2026-12-24)

Review performed by a subagent acting as a Linux kernel hwmon/devicetree/SPI
maintainer, read-only, before posting the v1 series; a second maintainer-style
review round on the 2026-12-25 follow-up is recorded in section 6. Artifacts
reviewed:
`patches/linux-0000-cover-letter-hwmon-add-mikrotik-rb-spi-ts.patch`,
`patches/linux-0001-dt-bindings-hwmon-add-mikrotik-rb-spi-ts.patch`,
`patches/linux-0002-hwmon-add-rb-spi-ts-driver.patch`,
`docs/rb-spi-ts-behavior-spec.md`,
`docs/rb-spi-ts-cleanroom-implementation.md`,
`docs/rb-spi-ts-upstream-scouting.md`,
`docs/rb-spi-ts-ram-test-plan.md`, and the patched Linux 7.5 merge-window
tree under `tmp/rb-spi-test/linux-7.5` (where the only files in scope are the
rb-spi-ts driver/binding/doc series; the tree also contains test-only board
bring-up patches). Status: **open — changes requested before posting**
(progress as of 2026-12-25: 2.2, 2.3, second-round I1/N1–N3 and B1 RAM
revalidation resolved; 2.1/base rebase still pending; see sections 5 and 6).

## 1. Verdict

**Changes requested (small, targeted). Overall risk: low for the tested
NetMetal ac2 path; moderate for upstream acceptance until the base-tree,
SPI-mode validation, and untested VBATT-scaling questions are resolved.**

What is in good shape:

- Both patches pass `checkpatch.pl --strict` (0 errors/warnings/checks).
- The binding is clean under `dt-doc-validate`, `dt-validate` on the example
  DTB, `dt-check-style --mode=strict`, and `yamllint`; the hwmon RST passes
  `rst2html --halt=warning`.
- The patch context matches `a79543c10b20` (the base snapshot files in
  `tmp/rb-spi-test/series-repo` are byte-identical to that commit) and the
  patch bodies match the tested tree.
- The 9-byte frame, response offsets, decode, temperature formula, channel
  numbering (`in0`/`in1`, `temp1`), labels, `-ENODATA` handling, hwmon-core
  serialization assumption, HALF_DUPLEX rejection, and cacheline-sized DMA
  buffers are all technically sound and consistent with the behavior spec.
  `spi_sync_transfer()` and the devm/device-property idioms match current
  hwmon practice.
- Permission/MAINTAINERS/Kconfig/Makefile/doc/index wiring is complete and
  alphabetically placed.
- Disclosure is unusually complete: tools/model, prompt summary, affected
  portions, static and hardware testing, and human DCO responsibility are
  all stated, with no AI Signed-off-by. No disclosure-compliance blocker.

Why not ready to post as-is: the series is still based on a 7.5 merge-window
snapshot rather than the post-7.5-rc1 target tree, the probe validation does
not reject all SPI mode bits that the inherited binding permits, and one
exposed channel (`in0`/VBATT) has an unverified hardcoded scale on a
board-level compatible.

## 2. Blocking issues

### 2.1 Base commit is a merge-window snapshot, not the posting base

- `patches/linux-0000-cover-letter-hwmon-add-mikrotik-rb-spi-ts.patch:34-36,45,97`
- `docs/rb-spi-ts-upstream-scouting.md:313-317`
- `docs/rb-spi-ts-cleanroom-implementation.md:193-211`

The cover letter declares `base-commit: a79543c10b2022bbe6bc557a4c2f945f3b959e9e`
(torvalds master during the 7.5 merge window) and ties all static and
hardware validation to that snapshot, while the documented plan is to post
**after 7.5-rc1** targeting 7.6. Before posting, the series must be rebased
onto the current `hwmon-next`/7.5-rc1-or-later tree, regenerated with `git
format-patch --base=auto --cover-letter`, and the cover letter updated with
the new base/check results. Since `Documentation/hwmon/index.rst`, `Kconfig`,
`Makefile`, and `MAINTAINERS` are fast-moving, re-run `checkpatch`,
`dt_binding_check`/`dt-doc-validate`/`dt-validate`, the `W=1`/sparse builds,
and at least a build/smoke check on the rebased tree. Re-check the claim that
the hwmon subtree matches `cc857992480e`; that commit is not verifiable from
the shallow local clone and will likely be stale by posting time.

### 2.2 SPI mode/controller validation is incomplete relative to the inherited DT schema

- `drivers/hwmon/rb-spi-ts.c:187-203` (patch 2 lines 368-384)
- `Documentation/devicetree/bindings/hwmon/mikrotik,rb-spi-ts.yaml:41-42`

The binding includes `spi-peripheral-props.yaml`, which permits
`spi-tx-bus-width`, `spi-rx-bus-width`, `spi-cs-high`, etc. The probe
rejects only `SPI_CPOL|SPI_CPHA|SPI_LSB_FIRST|SPI_3WIRE` and
`SPI_CONTROLLER_HALF_DUPLEX`.

Concrete gaps:

- `spi-tx-bus-width = <0>` / `spi-rx-bus-width = <0>` set `SPI_NO_TX` /
  `SPI_NO_RX` in `spi->mode`. Those pass probe, then every
  `spi_sync_transfer()` fails with `-EINVAL` at read time, leaving a
  registered hwmon device whose attributes always error.
- `SPI_TX_DUAL`/`SPI_RX_DUAL`/`SPI_TX_QUAD`/`SPI_RX_QUAD`/`SPI_TX_OCTAL`/`SPI_RX_OCTAL`
  are not rejected; if the controller supports them they can survive
  `spi_setup()` (or, if unsupported, `spi_setup()` only warns/clears them),
  producing a bus configuration inconsistent with the single-lane ADS7846
  protocol.
- Controllers with `SPI_CONTROLLER_NO_RX` / `SPI_CONTROLLER_NO_TX` (which can
  be set without `SPI_CONTROLLER_HALF_DUPLEX`) are also not rejected up
  front.
- `SPI_CS_WORD`/`SPI_LOOP` similarly affect framing if ever present;
  consider rejecting all mode bits except `SPI_CS_HIGH`, or explicitly
  masking/validating the affected bits before `spi_setup()`.

At minimum, reject all unsupported `spi->mode` bits (including `SPI_NO_TX`,
`SPI_NO_RX`, and DUAL/QUAD/OCTAL) and check `spi->controller->flags &
(SPI_CONTROLLER_HALF_DUPLEX | SPI_CONTROLLER_NO_RX | SPI_CONTROLLER_NO_TX)`.
Optionally also constrain the binding so it documents only single-lane mode
0 usage.

**Resolution note (2026-12-25):** Implemented — the probe rejects all
`spi->mode` bits except `SPI_CS_HIGH` (covering `SPI_NO_TX`/`SPI_NO_RX`,
DUAL/QUAD/OCTAL, `SPI_CS_WORD` and `SPI_LOOP`) and controllers with
`SPI_CONTROLLER_HALF_DUPLEX | SPI_CONTROLLER_NO_RX | SPI_CONTROLLER_NO_TX`.
The binding constrains `spi-tx-bus-width`/`spi-rx-bus-width` to 1 and
forbids `spi-lsb-first`. Static checks were rerun clean; the new probe
rejection paths remain compile/static-only (no hardware probe-failure test
claimed).

### 2.3 VBATT scaling is hardcoded and explicitly unverified on a board-level compatible

- `drivers/hwmon/rb-spi-ts.c:27-28,93-97` (patch 2 lines 208-209,274-279)
- `Documentation/hwmon/rb-spi-ts.rst:38-40`
- `patches/linux-0002-...:23-24,36-38`
- `patches/linux-0000-...:12-14,59-61`
- `docs/rb-spi-ts-behavior-spec.md:134-148,186-192`

The driver hardcodes ADS7846 internal 2.5 V reference and 4:1 divider for
`in0`/VBATT. The only tested board has VBATT unconnected (reads ~0), the
behavior spec says the vendor driver derives both voltage channels from
board-calibrated RouterOS `hcfg(25)` ratios (default raw 1/1), and the series
explicitly lists VBATT with an actual input voltage as untested. The
compatible is `mikrotik,rb-spi-ts` (board sensor), not a verified TI part, so
asserting ADS7846 internal-divider semantics for future RouterBOARD models is
not established.

Before posting, either:

- provide a concrete justification/measurement that the ADS7846 2.5 V/4:1
  formula applies to RouterBOARD hardware (or is chip-level guaranteed for
  the actual part), or
- model VBATT scaling as a DT property like VAUX (or optional, with a clear
  rejection), or
- drop `in0`/VBATT from the initial driver until a board with VBATT
  connected is verified.

At minimum, this needs explicit maintainer-visible justification rather than
relying only on the untested note; it is a user-visible voltage with
unverified accuracy.

**Resolution note (2026-12-25):** Drop `in0`/VBATT (and its unverified
hardcoded 2.5 V/4:1 scaling) from the initial `rb-spi-ts` driver, exactly as
suggested above, and document that it can be added later only for a verified
battery-connected RouterBOARD variant. The NetMetal ac² has no battery
connector or battery accessory; official MikroTik battery-capable accessories
are external PoE UPSes detected via input voltage (VAUX), RouterOS health
reports only voltage and temperature, and VBATT reads ~0 on this board.

Status (2026-12-25): implemented — the driver exposes only `in0` = VAUX and
`temp1` = board temperature; the binding, hwmon doc, commit messages, cover
letter, OpenWrt carry and behavior spec were updated. Current-revision RAM
revalidation completed 2026-12-25 (see section 6).

## 3. Non-blocking suggestions / nits / prerequisites

- **Missing upstream DTS user / prerequisite:** there is no DTS patch in the
  series and no mainline NetMetal ac2 board support, so the only in-tree user
  is the binding example. State the plan for the board DTS submission and
  that hardware validation used test-only board DTS/initramfs (and other
  test-only bring-up patches). Expect a maintainer to ask where/how the
  compatible will be used upstream.
- **DT property design risk:** `mikrotik,vaux-lsb-microvolt` is a
  unit-bearing calibration factor derived from RouterOS `/system health`
  display readings, not a measured schematic divider/reference. It validates
  cleanly (the standard `-microvolt` suffix exempts it from a `$ref` type),
  but there is no existing `-lsb-microvolt` precedent. Be prepared for DT
  maintainers to request a physical divider/reference property or stronger
  provenance; consider pre-asking `devicetree@vger.kernel.org` and
  documenting the measurement uncertainty in the binding/cover letter.
- **Binding wording:** “differential temperature input” describes the
  board-level interpretation; the chip uses two single-ended temperature
  channels combined by the driver. Consider “two temperature channels
  combined differentially” and explicitly mention the sensor-only/no
  regulator/irq constraints (already mostly implied by
  `unevaluatedProperties: false`).
- **Cover letter accuracy/disclosure polish:**
  - `dt_binding_check` produced an unrelated `soc/qcom/qcom,eud.yaml`
    parse-ignore warning (`tmp/rb-spi-test/dt-binding-check.log`). Say “clean
    for the new binding” or note the unrelated base warning rather than
    unqualified “clean”.
  - The temperature claim “within about one raw LSB” is slightly generous
    for the OpenWrt run (`10.22–13.11 °C` vs RouterOS `12–13 °C`, and
    `10.2–14.6 °C` overall); consider stating per-run ranges or “within ADC
    quantization/run-to-run noise”.
  - `50.57 V` vs RouterOS `50.4–50.5 V` is at the edge of the 0.1 V display
    rounding; clarify the comparison.
  - Disclosure says driver/binding/doc/patch/cover text; consider saying “all
    files in the series” to cover Kconfig/Makefile/MAINTAINERS entries, and
    keep the model description (“DeepSeek model” vs “DeepSeek V4.1 Flash”)
    consistent between cover letter and commit messages.
  - Mention that the hardware test used test-only board DTS/initramfs and
    other test-only bring-up patches not included in the series.
- **Supporting doc inconsistency:** `docs/rb-spi-ts-behavior-spec.md:146-148,191-192`
  still describes the abandoned rational `mikrotik,vaux-scale = <55 4>`
  (default 1/1) design and `rb2011-spi-ts` scale properties, while the final
  series uses required `mikrotik,vaux-lsb-microvolt = <13750>` and no legacy
  compatible. Update the supporting doc so reviewers/submitters do not see
  contradictory property descriptions.
- **Driver nits:**
  - Only `DIV_ROUND_CLOSEST_ULL` from `<linux/math.h>` is used; include
    `<linux/math.h>` directly instead of (or in addition to) `<linux/math64.h>`
    for submit-checklist hygiene.
  - Add a brief comment explaining the temperature transfer constants
    (`1445 m°C/LSB`, `273000 m°C` offset) as sensor/vendor-derived conversion
    constants; the hwmon doc has the formula but the source constants are
    unexplained.
  - `rb_spi_ts_get_vaux_lsb()` is called after the buffer allocations; parse/
    validate the DT property before allocating to avoid unnecessary
    allocations on malformed DT (minor).
  - Consider `MODULE_AUTHOR`, an explicit static/compile-time guarantee that
    `SMP_CACHE_BYTES >= RB_SPI_TS_FRAME_LEN`, and a comment on why 1 MHz /
    sensor maximum SPI clock is not enforced (or document the sensor maximum
    in the binding).
  - `#define RB_SPI_TS_LSB_UV_MAX 1000000` duplicates the binding maximum; a
    comment cross-referencing the schema is helpful.
  - Kconfig/help and docs alternate between “ADS7846-compatible” and
    “ADS7846/TSC2046-compatible”; make them consistent.
- **Documentation nits:** use ``/dev/ts`` code markup; “a regulator and an
  input device”; consider adding the DT compatible/module name to the hwmon
  doc; run `make htmldocs` (only `rst2html` is recorded, while
  submit-checklist prefers a docs build).
- **Tests:** `-ENODATA` and invalid-mode/probe-failure paths are not
  hardware-tested (not claimed, acceptable); if the mode-validation fix is
  added, compile/static check it and ideally note it in the cover letter. The
  module build is compile-only; loading `rb-spi-ts.ko` on a spi-nor-shared
  bus is not separately recorded, though built-in RAM tests cover the driver
  path.

## 4. Questions a maintainer is likely to ask

1. **Why not extend `ads7846`?** The cover letter answers this well
   (IRQ/pendown/regulator/input-device requirements, existing hwmon ABI, raw
   temperature semantics), but expect follow-up: why not teach `ads7846` a
   sensor-only mode, and why not use the existing `ti-tsc2046e-adc` IIO ADC
   driver? Also explain why no `ti,ads7846`/`ti,tsc2046` fallback is safe
   (driver binding/modalias and existing driver probe constraints).
2. **Is `mikrotik,rb-spi-ts` really the right compatible?** It describes a
   board-level sensor/wiring rather than the TI chip. What RouterBOARD
   models/DTBs use `rb-spi-ts`/`rb2011-spi-ts`, and why are unprefixed legacy
   compatibles intentionally unsupported? Where will the mainline DTS user
   come from?
3. **What exactly is `mikrotik,vaux-lsb-microvolt = <13750>`?** How was it
   measured/derived, what is its uncertainty, and why not describe the actual
   external divider/reference (or use a standard voltage/divider property)?
   Why is it mandatory rather than optional? Will other boards need different
   values?
4. **Is VBATT’s 2.5 V reference + 4:1 internal divider actually present on
   this hardware, or only assumed from the ADS7846 datasheet/upstream
   driver?** Since VBATT is unconnected on the only tested board, why expose
   `in0` at all? Should there be a VBATT scaling property, or should the
   channel be omitted until a board verifies it?
5. **Temperature formula and filtering:** What is the provenance/meaning of
   `1445 * (TEMP1 - TEMP0) - 273000` (especially the 273000 offset), is it
   universal across RouterBOARD variants/TSC2046 parts, and is exposing
   unfiltered ±1 raw LSB (~1.4 °C) readings acceptable? Why no
   caching/hysteresis unlike the vendor driver?
6. **SPI constraints:** Should mode bits such as `SPI_NO_RX`/`NO_TX`,
   DUAL/QUAD/OCTAL, `SPI_CS_WORD`, and controller `NO_RX`/`NO_TX` flags be
   rejected (see blocking issue 2.2)? Should the driver enforce/document a
   maximum SPI clock (only 1 MHz was validated)? How is the shared SPI bus
   with the boot flash protected on boards where CS1 is not the default chip
   select?
7. **`-ENODATA` for `0xffff`:** The vendor driver maps all-ones to 0; this
   driver makes sysfs reads fail with `-ENODATA`. Is that the desired hwmon
   ABI behavior, and should it be per-channel/reported differently?
8. **Concurrency/DMA:** Confirm that no path other than hwmon sysfs callbacks
   accesses the shared buffers (and that relying solely on `hwdev->lock` is
   intentional), and confirm `SMP_CACHE_BYTES`-sized separate
   `devm_kzalloc()` buffers satisfy the DMA alignment requirement on the
   intended ARM32/non-coherent controllers (would
   `ARCH_DMA_MINALIGN`/`dma_get_cache_alignment()` or `____cacheline_aligned`
   be safer?).
9. **Hardware validation claims / reproducibility:** Were the
   positive/negative runs done with the exact submitted driver/binding
   revision (not just the OpenWrt carry), what test-only
   DTS/initramfs/board patches were used, and are the RouterOS health
   comparisons precise enough to validate the 13750 µV/LSB value? The cover
   letter says “matching” but the observed 50.57 V vs 50.4–50.5 V range is
   near display rounding.
10. **Generated-content and review responsibility:** Which parts were
    AI-drafted versus human-edited, has the human submitter personally
    reviewed/understands every line and independently reproduced or verified
    the tests, and can they defend the design choices above? The disclosure
    is compliant, but maintainers may ask for explicit confirmation and more
    detail on the test scripts/static-check interpretation.
11. **Posting mechanics:** Confirm the final rebase onto
    `hwmon-next`/post-7.5-rc1, updated `base-commit:` and check results, and
    appropriate Cc list (`linux-hwmon@vger.kernel.org`,
    `devicetree@vger.kernel.org`, Rob/Krzysztof/Conor, Guenter; `linux-spi`
    is not required by `get_maintainer.pl` for these paths).

## 5. Resolution status (2026-12-25)

- **2.1 open:** torvalds master is still `a79543c10b20` and `hwmon-next`
  still `cc857992480e` as of 2026-12-25, so the post-7.5-rc1 rebase cannot
  be done yet. Rebase, static-check rerun and `git format-patch --base=auto
  --cover-letter` regeneration remain required at posting time.
- **2.2 resolved in patches:** see the resolution note above; checkpatch,
  `dt_binding_check`, `dt-validate`, `dt-check-style`, `yamllint`, sparse
  `C=1`/`C=2` and `W=1` ARM builds are clean on the current base.
- **2.3 resolved in patches:** see the resolution note above; driver,
  binding, hwmon doc, OpenWrt carry and supporting docs are consistent.
- **Non-blocking nits addressed:** direct `<linux/math.h>` include,
  temperature-constant comment, DT property parsed before allocations,
  `MODULE_AUTHOR`, `static_assert(SMP_CACHE_BYTES >= RB_SPI_TS_FRAME_LEN)`,
  LSB-max schema cross-reference, consistent ADS7846/TSC2046 wording,
  binding wording/constraints, hwmon RST markup/module/compatible text,
  `make htmldocs SPHINXDIRS=hwmon` (clean for the new doc), cover-letter
  wording/disclosure accuracy and behavior-spec/implementation-doc
  consistency.
- **Still pending before posting:** posting-base rebase; RAM revalidation
  and cover-letter/commit evidence update were completed on 2026-12-25 (see
  section 6).

## 6. Second maintainer-style review round (2026-12-25)

A second read-only subagent review (using the `sashiko-kernel-review`
methodology plus a direct hwmon/DT/SPI maintainer-style pass) found no new
driver-logic regression in the 2026-12-25 follow-up, but returned
**changes requested before posting**:

- **B1 — pending hardware validation / old-ABI evidence (resolved
  2026-12-25):** current revision RAM-validated positive/negative on
  OpenWrt 6.18 and exact upstream 7.5/hwmon-next plus three probe-rejection
  negative DTBs (3 MHz/missing `spi-max-frequency`, missing
  `mikrotik,vaux-lsb-microvolt`). OpenWrt: `in0`=VAUX 50435–50463 mV,
  `temp1`=board 11665–13110 m°C; upstream: 50504–50531 mV /
  13110–14555 m°C; labels VAUX/board, no `in1_*`; 20/20 reads; MTD hashes
  unchanged; GPIO45 high. Paired RouterOS health 50.4–50.5 V / 14–19 °C
  gives implied LSB intervals 13719–13754 (OpenWrt) and 13701–13763
  (upstream) µV/LSB, both containing 13750. Negative controls exposed no
  `rb_spi_ts` hwmon; probe negatives failed with expected diagnostics
  (`unsupported SPI frequency 3000000 Hz`, `unsupported SPI frequency
  50000000 Hz`, `missing mikrotik,vaux-lsb-microvolt`), no hwmon and
  unchanged MTD hashes. Cover letter and patch 2 commit message updated
  with this current-revision evidence; full results in
  `docs/rb-spi-ts-ram-test-plan.md`.
- **B2 — base commit still 7.5 merge-window snapshot (open):** still
  `a79543c10b20`; rebase onto post-7.5-rc1/current `hwmon-next`, regenerate
  the series with `--base=auto --cover-letter`, and rerun checks at posting
  time.
- **I1 — `spi-max-frequency` not required/bounded and no driver clock limit
  (resolved):** the binding now requires `spi-max-frequency` and limits it
  to the ADS7846/TSC2046 2.5 MHz maximum (board uses 1 MHz); the driver
  rejects missing or above-2.5-MHz clocks. The hwmon doc, OpenWrt 6.18
  carry and test plan are synced. `dt-validate` on negative DTS variants
  reports the required/maximum diagnostics; static checks were rerun clean.
- **N1 — stale behavior-spec numbers/temperature wording (resolved):**
  `docs/rb-spi-ts-behavior-spec.md` now labels earlier-revision evidence
  separately, states the current-revision pending status, and replaces the
  "within noise/ambient" claim with the observed ranges and 1.445 °C/LSB /
  ±1–3 LSB quantization/jitter explanation. Historical `in1`/`in2` values
  in README/clean-room are explicitly marked historical.
- **N2 — patch 2 "within about 1 LSB" wording (resolved):** the commit
  message now gives per-run temperature ranges vs RouterOS with the
  quantization/no-filtering caveat.
- **N3 — test-tree artifact divergence (resolved):** `linux-7.5` test tree,
  `final-files` copies, OpenWrt 6.18 tree and `ow980-check` were synced to
  the exact final patches before rerunning static checks; logs under
  `tmp/rb-spi-test/` were regenerated.
- **VAUX calibration provenance (question 3, measured 2026-12-25):**
  `mikrotik,vaux-lsb-microvolt` is derived from RouterOS `/system health`
  (0.1 V display steps → about ±0.05 V rounding) plus raw counts
  3668–3680 across runs and ±1–3 LSB ADC jitter; no mainline
  `-lsb-microvolt` precedent exists. `docs/rb-spi-ts-ram-test-plan.md`
  records 5 RouterOS health samples before and after each RAM boot, 20
  hwmon VAUX cycles, implied LSB intervals and the filled results table.
  Binding description, hwmon doc and cover letter state the calibration
  provenance/uncertainty.
- **IIO `ti-tsc2046` rationale (question 1, resolved):** added to the cover
  letter and patch 2 commit message (requires an interrupt and models
  per-channel IIO channels rather than board-level differential
  temperature/supply semantics).

Static checks rerun on 2026-12-25 after these edits (base still
`a79543c10b20`): checkpatch `--strict` 0 errors/warnings/checks, `make
dt_binding_check`, `dt-doc-validate`, `yamllint`, `dt-check-style
--mode=strict`, `dt-validate` valid example + missing/3 MHz
`spi-max-frequency` diagnostics, `rst2html --halt=warning --strict`,
`make htmldocs SPHINXDIRS=hwmon`, sparse `C=1` built-in/module and `C=2`
built-in, `W=1` 32-bit ARM built-in/module, and OpenWrt 6.18 `W=1` compile:
all clean for the `rb-spi-ts` files. Current-revision RAM revalidation
(B1), calibration comparison and probe-rejection negative DTBs are
complete. Posting-base rebase (B2) and final cover-letter regeneration /
static-check rerun on the new base remain pending before posting.
