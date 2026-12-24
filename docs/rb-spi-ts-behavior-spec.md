# RouterOS 7.25.2 RB SPI temperature/voltage sensor behavior specification (clean-room)

Offline reverse-engineering output for the MikroTik NetMetal ac²
(`RBD23UGS-5HPacD2HnD`) board sensor on SPI chip-select 1, plus 2026-12-24
OpenWrt 6.18.68 RAM-boot hardware validation. Scope: the SPI framing,
command set, raw sample format, channel mapping, scaling and shared-bus
constraints needed for an independent hwmon-only driver. No vendor source
is available or reproduced; constants and framing are behavioural facts
derived from the disassembled module and verified against the device.

Device-unique identifiers (serial number, MAC addresses, calibration data)
are omitted.

## Confidence labels

- **verified** — unambiguous disassembly/symbol+relocation evidence or
  direct hardware observation.
- **derived** — strong inference from the binary and runtime observations,
  consistent with all evidence but not directly observable.
- **open** — not established; needs further hardware/experimental proof.

## Citation convention

`ts.ko` from RouterOS 7.25.2 (`lib/modules/5.6.3/misc/ts.ko`, ARM32 EABI5,
unstripped): `.text` section file offset base `0x34`, load address base `0`.
Addresses below are section-relative `.text` addresses; file offset is
`0x34 + address`. Example: `show_val @0x728` is file offset `0x75c`.

---

## 1. Device, bus and power wiring

- The real board `dtb_config` contains `spi-ts@1` under `spi@78b5000`
  (BLSP1 QUP1, shared with the SPI NOR flash at `reg = <0>`):
  - compatible `rb-spi-ts` (**verified**, DTB);
  - `reg = <1>`, `spi-max-frequency = <1000000>` (**verified**, DTB);
  - `qcom,gpio-cs1 = <&tlmm 45 1>`: chip-select 1 is **GPIO45,
    active-low** (**verified**, DTB + hardware).
- RouterOS `ts.ko` registers a SPI driver whose of-match table carries both
  `rb-spi-ts` and `rb2011-spi-ts`; the same driver also implements the
  RB2011 touchscreen/LCD/misc `/dev/ts` interface (out of scope here).
- The sensor shares MISO with the boot flash. Holding GPIO45 low keeps CS1
  asserted and corrupts every flash read; GPIO45 must be driven high
  (deselected) whenever the sensor is not being addressed. On OpenWrt the
  flash is on `cs-gpios` index 0 (GPIO12 active-low) and the sensor must be
  added as index 1 (GPIO45 active-low); the earlier board-support DTS kept
  GPIO45 as an output-high hog until the driver/CS1 mapping was carried
  (**verified** from the Phase 1 read-failure root cause and RAM tests).
- SPI mode: mode 0 (`CPOL=0`, `CPHA=0`), 8-bit words, MSB first; the vendor
  driver does not override `spi_device` mode/bits_per_word, and DTS specifies
  none (**verified** disassembly + hardware). 1 MHz is the DTB limit;
  hardware validation ran at 1 MHz.

## 2. Protocol and framing

### 2.1 ADS7846/TSC2046 command set — verified

The device is ADS7846/TSC2046-compatible at the command/response level.
Control bytes are the standard single-ended 12-bit commands:
`START(0x80) | (channel << 4) | SER(0x04) | power_bits(0x02)`.

| Logical channel | ADS7846 channel A2A0 | Vendor command | Raw sample |
| --- | --- | --- | --- |
| VBATT | `010` (2) | `0xa6` | `out[0]` |
| VAUX | `110` (6) | `0xe6` | `out[1]` |
| TEMP1 | `111` (7) | `0xf6` | `out[3]` |
| TEMP0 | `000` (0) | `0x86` | `out[2]` |

Command bytes `0xa4/0xe4/0xf4/0x84` with the low power-mode bits supplied by
the read helper (`mask = 0x02` for hwmon reads); the vendor hwmon path always
uses these four exact bytes. Hardware probing also exercised all four
power-bit combinations (`0x00..0x03`) for every channel; all return the same
channel values (within ADC noise), and all-ones (`0xffff`) is treated as 0.

### 2.2 Vendor batch frame — verified (hardware)

The vendor hwmon read helper (`@0x430`) builds a **single 9-byte full-duplex
transfer**:

- TX: `[0xa6, 0x00, 0xe6, 0x00, 0xf6, 0x00, 0x86, 0x00, 0x00]`
  (commands at byte offsets 0, 2, 4, 6; zero padding elsewhere).
- RX: four 16-bit big-endian responses at byte offsets 1..2 (VBATT),
  3..4 (VAUX), 5..6 (TEMP1), 7..8 (TEMP0); byte 0 is ignored.
- Sample decode (`convert @0x1c`): if the big-endian 16-bit word is
  `0xffff` return 0; otherwise `(be16 >> 3) & 0xfff`. Bit 15 is discarded;
  bits 14..3 are the 12-bit conversion value. This is the standard ADS7846
  BE12-in-16-bits format.

The vendor driver also supports an optional leading zero-byte transfer of
1–4 bytes (`pre_tx_0padding` from platform data, clamped to 4). On this
board `pad = 1..4` produced the same responses as no padding; padding is not
required for correct readings. Interface reads without padding
(**verified** RAM boot).

### 2.3 ADS7846 single-channel framing — verified (hardware)

A standard ADS7846 per-channel frame also works on this device: a 3-byte
full-duplex transfer `tx = {cmd, 0, 0}` returns the 16-bit sample in
`rx[1..2]` (same decode). All four single-channel reads matched the batch
frame raw values. This confirms true ADS7846/TSC2046 compatibility rather
than a proprietary frame; however the vendor path uses the pipelined 9-byte
batch frame, and mainline `ads7846` is an input/touchscreen driver requiring
touchscreen/IRQ/regulator hardware and exposing raw temp0/temp1 rather than
the board differential temperature/voltage scaling. The clean-room choice is
therefore a small dedicated hwmon driver using the verified 9-byte frame.

## 3. Channel observations on NetMetal ac²

Raw 12-bit counts observed on the target (1 MHz, mode 0; values jitter by
±1–3 LSB):

| Channel | Raw counts | Notes |
| --- | --- | --- |
| VBATT (`0xa6`) | `0..2` | effectively unconnected/zero on this board; all PD-bit variants and single/batch frames read ~0 (**verified**) |
| VAUX (`0xe6`) | `3674..3680` | board supply monitor; corresponds to RouterOS `/system health` voltage ≈50.5 V (**verified**) |
| TEMP1 (`0xf6`) | `1258..1262` | differential temperature pair (`TEMP1 - TEMP0` ≈196..198 counts) |
| TEMP0 (`0x86`) | `1061..1065` | differential temperature pair |

RouterOS `/system health` displayed `voltage 50.5 V` and `temperature
12..16 C` around the test runs (50.4 V / 12–13 C at the final restore). The
temperature raw pair gives 10.2–13.1 °C with the vendor formula below (one
count ≈1.445 °C, so instantaneous raw reads step by ~1.4 °C; RouterOS
applies a hysteresis filter, section 4). On the final RAM validation,
scaled VAUX read 50448–50476 mV and the differential temperature read
10220–11665 m°C while RouterOS reported 50.4 V / 12–13 C; the VBATT channel
read 0 throughout. The 2026-12-24 hardware validation confirmed the
single-channel ADS7846 frames and all PD-bit variants below in addition to
the vendor 9-byte batch frame.

## 4. Scaling and hwmon attributes

### 4.1 Voltage scaling

Vendor `show_val @0x728` computes:

- `in1_input` (VBATT, `out[0]`): `raw * (100 * num1) / den1`
- `in2_input` (VAUX, `out[1]`): `raw * (100 * num2) / den2`

The two rational pairs come from RouterOS `get_hcfg(25)` in probe
(`ts_spi_probe @0x94c`, calls at `0xbd0..0xc74`); if unavailable the module
default is 1/1 (raw value). Runtime `probe` validates the hcfg record and
writes `100 * num` into `.data+0x6c`/`0x74` and `den` into
`.data+0x70`/`0x78`. The vendor maximum/default scale is board-calibrated.
On this board VBATT is zero; VAUX raw 3675–3680 corresponds to RouterOS
50.5 V, i.e. ≈13.75 mV/count (`55/4` mV per LSB) (**derived** from raw +
RouterOS health; exact hcfg integer pair is **open**). The clean-room driver
uses a DT rational scale property (default 1/1) and the board DTS supplies
`mikrotik,vaux-scale = <55 4>`.

### 4.2 Temperature scaling — verified

`show_val @0x7ac` computes the differential sensor temperature in
millidegrees Celsius:

`temp1_input = 1445 * (TEMP1 - TEMP0) - 273000`

Constants: `movw r1, #0x5a5` (1445) and literal `0xfffbd598` (-273000);
`mla r2, r1, r3, r2` with `r3 = TEMP1 - TEMP0`. Each raw count difference is
therefore 1.445 °C. Hardware validation reproduced this formula (10.2–13.1
°C raw, matching the 14–16 °C RouterOS health range within noise/ambient).

### 4.3 Vendor hwmon attribute set and filtering

Vendor `ts.ko` registers a hwmon group with `in1_label`/`in1_input`/
`in1_min`/`in1_max`, `in2_label`/`in2_input`/`in2_min`/`in2_max`,
`temp1_label`/`temp1_input` and a `raw` attribute; labels/modes are only
made visible from DT properties or legacy platform data
(`va1-label/va1-min/va1-max/va2-label/va2-min/va2-max/temp-label/swap-va1-va2`).
It also implements a 450-jiffy cached read and a hysteresis/retry filter for
the two temperature channels (retries raw read up to 4 times if temp channel
changed by >3 counts; ±1 LSB steps gated by fractional accumulators). The
clean-room driver implements only `in1_input` (VBATT), `in2_input` (VAUX)
and `temp1_input`; no labels/limits/raw, no cache/filter, no touchscreen/LCD/
misc `/dev/ts` code, and no RouterOS `get_hcfg()` dependency.

## 5. Shared-bus safety requirements

- `cs-gpios = <&tlmm 12 GPIO_ACTIVE_LOW>, <&tlmm 45 GPIO_ACTIVE_LOW>` so
  index 0 = flash and index 1 = sensor `reg = <1>`.
- Remove the GPIO45 output-high hog only when CS1 is controlled by the SPI
  core/controller for sensor transactions; the line must be high whenever
  the flash is accessed.
- The sensor reads share the SPI controller with MTD; every validation must
  check MTD read hashes before and after hwmon accesses.

## 6. Open questions

- Exact RouterOS `hcfg(25)` integer ratio for VAUX (13.75 mV/count fits
  RouterOS health within its 0.1 V display precision; exact rational is
  **open** offline; driver makes it a DT property).
- Whether legacy `rb2011-spi-ts` boards use different voltage dividers; the
  DT scale properties cover them.
