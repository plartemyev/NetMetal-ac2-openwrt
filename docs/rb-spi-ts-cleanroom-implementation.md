# Clean-room RB SPI sensor implementation (NetMetal ac²)

This document records the clean-room hwmon-only implementation for the
NetMetal ac² board SPI sensor, the Linux upstream series, the OpenWrt carry
patch and the 2026-12-24 RAM-boot validation evidence. Behavioural facts
come from `docs/rb-spi-ts-behavior-spec.md`; no vendor `ts.ko` code was
copied.

## Deliverables

- `docs/rb-spi-ts-behavior-spec.md` — sanitized protocol/scaling spec.
- `patches/linux-0001-dt-bindings-hwmon-add-mikrotik-rb-spi-ts.patch` —
  upstream DT binding + MAINTAINERS entry.
- `patches/linux-0002-hwmon-add-rb-spi-ts-driver.patch` — upstream minimal
  hwmon driver (`drivers/hwmon/rb-spi-ts.c`, Kconfig, Makefile).
- `patches/openwrt-0003-ipq40xx-add-rb-spi-ts-hwmon-support.patch` —
  separate OpenWrt carry: adds generic pending kernel patch
  `980-hwmon-rb-spi-ts.patch` (driver + binding), enables
  `CONFIG_HWMON=y` and `CONFIG_SENSORS_RB_SPI_TS=y` in
  `target/linux/ipq40xx/config-6.18`, wires `spi-ts@1` on `reg = <1>` at
  1 MHz with GPIO45 as CS1 (`cs-gpios` second entry) and removes the GPIO45
  output-high hog from the board DTS. `patches/openwrt-0001-...` stays
  unchanged (safe hog without the sensor node/carry).
- `tmp/openwrt-snapshot/` build tree and generated RAM initramfs (gitignored
  private test overlay; image sha256 recorded below in private notes).

No custom `kmod-*` package is added; the driver is built-in.

## Implementation summary

- Compatible strings: `mikrotik,rb-spi-ts` (new binding) plus legacy
  `rb-spi-ts` / `rb2011-spi-ts`; SPI device IDs for the legacy names.
- One 9-byte full-duplex SPI frame at 1 MHz, mode 0:
  TX `a6 00 e6 00 f6 00 86 00 00`; big-endian 16-bit responses at offsets
  1/3/5/7, `0xffff` → 0, `(be16 >> 3) & 0xfff`.
- Exposes `in1_input` (VBATT raw, unconnected ~0 on this board),
  `in2_input` (VAUX board supply) and `temp1_input`
  (`1445 * (TEMP1 - TEMP0) - 273000` m°C) using the vendor hwmon attribute
  names; channel 0 is a hidden hwmon placeholder so names stay
  `in1_input`/`in2_input`.
- Voltage scaling is rational via optional DT properties
  `mikrotik,vbatt-scale` and `mikrotik,vaux-scale` (`mV = raw * num / den`,
  default 1/1). Board DTS sets `mikrotik,vaux-scale = <55 4>` (13.75 mV/LSB,
  matching RouterOS health 50.4–50.5 V at raw 3674–3680 counts). No
  RouterOS `get_hcfg()` dependency.
- No touchscreen/LCD/misc `/dev/ts`, no cached/filtered read state, no
  labels/min/max/raw extras.

## Static checks

- `scripts/checkpatch.pl --strict --no-tree --no-signoff` on the driver and
  binding files: 0 errors/warnings/checks. Upstream patch 1: clean. Patch 2
  reports only the standard MAINTAINERS heuristic when checked standalone
  outside a tree with patch 1 applied; the series adds the MAINTAINERS entry
  in patch 1.
- `dt-validate` on the build DTB with the new binding schema: no
  `spi-ts@1`/`mikrotik,rb-spi-ts` diagnostics (only pre-existing OpenWrt
  dt-schema warnings such as `realtek,rtl8152.yaml` and legacy node names).
- Clean OpenWrt snapshot build: kernel prepare + compile with the final
  generic patch and image build completed with `CONFIG_HWMON=y`,
  `CONFIG_SENSORS_RB_SPI_TS=y`; final clean rebuild reproduces the
  RAM-validated initramfs (8,787,060 bytes, sha256
  `da82d64bad88217fbbbf43c4bc9cbe6c34e424adaee0e642b77bd7c6516685c1`).

## RAM validation (2026-12-24, netbooted initramfs, no flash writes)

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

The Linux driver + binding series is prepared under `patches/linux-0001-*`
and `patches/linux-0002-*` for submission to the hwmon/SPI/DT maintainers
(`linux-hwmon@vger.kernel.org`, DT list); upstream submission/Link is still
pending. The OpenWrt board PR remains independent: `openwrt-0001` carries
the GPIO45 hog until `openwrt-0003` (driver carry) is applied.
