# MikroTik NetMetal ac² hardware specification

Offline reverse-engineering output for `RBD23UGS-5HPacD2HnD`
(product code `RBD23UGS-5HPacD2HnD-NM`).

Derived without hardware access on 2026-12-21 from the Phase 1 flash dump,
`dtb_config`, `hard_config`, `soft_config`, netboot probe captures and the
RouterOS 7.25.2 `arm` package contents. Device-unique values (serial number,
MAC addresses, IMEI/ICCID/IMSI/SIM data, calibration data, keys and complete
dumps) are intentionally not reproduced here; they live only in the gitignored
offline kit.

Confidence labels:

- **verified** — directly observed in captured runtime data or verified against
  the dump.
- **derived** — deduced from vendor DTB/firmware structure; strong consistency
  with runtime capture.
- **open** — not proven offline; must be checked in the next hardware window.

## 1. Identity and baseline

| Item | Value | Confidence |
| --- | --- | --- |
| Model | `RBD23UGS-5HPacD2HnD` (NetMetal ac², `-NM` variant) | verified |
| Board identifier | `d23-dk` | verified |
| SoC | Qualcomm IPQ-4019, 4× Cortex-A7 | verified |
| RAM | 256 MiB (`0x10000000`, base `0x80000000`) | verified |
| Bootloader | RouterBOOT 7.25.2, `firmware-type ipq4000L` | verified |
| Factory OS | RouterOS 7.25.2, `wifi-qcom-ac` | verified |
| Board FDT model | `RBD23UGS-5HPacD2HnD`, compatible `qcom,ipq40xx-apdk01.1` | verified |
| DTS compatible | `mikrotik,netmetal-ac2` (upstream naming convention) | derived |

`hard_config` also reports `booter_version` 6.45.7 (minimum), `has usb: true`,
`has SIM: true`, `has SFP: true`, `has WiFi: true`, `has TS ADC: true`,
`no NAND: true`, `no UART: false`, `has POE out: false`, `has LCD: false`,
`has MicroSD: false`, and `has Vreg`/`has ATtiny`/`has PLC` false.

Product is an outdoor access point/router with PoE-in on `ether1`; there is no
PoE-out (`poe-out-simple` is disabled in the vendor DTB; `has POE out` false).

## 2. SPI NOR flash

| Item | Value | Confidence |
| --- | --- | --- |
| Part | GigaDevice GD25Q128, JEDEC `c8 40 18` | verified |
| Capacity / erase | 16 MiB, 64 KiB sectors | verified |
| SPI controller | `blsp1_spi1` (`spi@78b5000`) | verified |
| Pins | CS GPIO12; CLK/MOSI/MISO GPIO13/14/15 (`blsp_spi0`) | verified |
| Flash clock | up to 24 MHz (vendor DTB child 25 MHz; probe used lower) | derived |

The vendor DTB's `spi_0_pinmux` lists GPIO54–57. That is a stale/incorrect
template value for this board: hardware probing proved that the flash responds
only on GPIO12–15 (CS on GPIO12, data/clock on GPIO13–15), matching the
`qcom-ipq4019-hap-ac3-lte6-kit` pin group. Do not copy the vendor pinmux.

### Flash partition layout (16 MiB)

| Offset | Size | MTD name | Notes |
| --- | --- | --- | --- |
| `0x000000` | `0x80000` | `Qualcomm` | read-only |
| `0x080000` | `0x80000` | `RouterBoot` | parsed by `routerbootpart` |
| `0x08e000` | `0x02000` | `hard_config` | inside RouterBoot (`0xe000`) |
| `0x090000` | `0x07e26` | `dtb_config` | inside RouterBoot (`0x10000`) |
| `0x0bd000` | `0x01000` | `soft_config` | inside RouterBoot (`0x3d000`) |
| `0x0c0000` | `0x040000` | *(unassigned gap)* | no partition node in OpenWrt |
| `0x100000` | `0xf00000` | `firmware` | `compatible = "mikrotik,minor"` |

`hard_config` exposes the base MAC block and a `mac_count` of 4; the four
addresses are allocated in order: base+0 = `ether1`, base+1 = `sfp1`,
base+2 = 2.4 GHz Wi-Fi, base+3 = 5 GHz Wi-Fi (verified in RouterOS interface
report; actual values omitted).

### SPI temperature/voltage sensor on CS1

The real `dtb_config` contains a second SPI child on the same bus:

- `spi-ts@1`, compatible `rb-spi-ts`, `spi-max-frequency = <1000000>`
- chip-select 1 on **GPIO45** (`qcom,gpio-cs1 = <&tlmm 45 1>`)

RouterOS uses it for `/system health` voltage/temperature (probe capture:
~49.6 V, ~17 °C). OpenWrt has no `rb-spi-ts` driver in-tree. GPIO45 **must
not be driven low**, because the temperature sensor then shares MISO and
corrupts every flash read (this was the Phase 1 read-failure root cause). In
the OpenWrt DTS keep GPIO45 safely deselected with a GPIO hog driving it
output-high (proven in the dump DTB variant). The hAP ac³ LTE6 board.d GPIO
switch for LTE antenna on GPIO45 must **not** be added for this board.

## 3. Ethernet, switch and SFP

| Item | Value | Confidence |
| --- | --- | --- |
| PHY package | Qualcomm QCA8072, PHY ID `0x004dd0b2` | verified |
| Physical ports | 2: `ether1` (copper, PoE-in) and `sfp1` (SFP cage) | verified |
| Copper PHY | MDIO address 3, switch MAC port 4 | verified |
| SFP PHY | MDIO address 4 (QCA807x combo port), switch MAC port 5 | derived |
| Switch | IPQ4019 internal QCA8337N-derived switch (qca8k-ipq4019) | verified |
| PSGMII | ESS interface = PSGMII | verified |

MDIO scan on the target showed PHY ID `0x004dd0b2` at addresses 0–4 and the
PSGMII PHY at address 5. Only two physical ports exist on the QCA8072:
address 3 is the active copper `ether1` link (observed as the active link on
PHY3 during the probe), and address 4 is the combo port wired to the SFP cage.
Vendor `edma` `port_map = <0x03 0x20004 0xffffffff>` encodes the same two
external ports (3 and 4), with the second carrying the combo/SFP flag
(`0x20000`).

OpenWrt DTS mapping:

- CPU port 0: internal fixed link to `gmac`.
- Switch port 4 (`port@4`) -> `ethphy3` (MDIO 3), label `ether1`.
- Switch port 5 (`port@5`) -> `ethphy4` (MDIO 4), label `sfp1`.
- Switch ports 1–3 and PHY addresses 0–2 are unused; disable/remove them from
  the active configuration so only the two real PHYs are part of the package.
- PHY package mode is `psgmii`. Upstream in-tree QCA807x examples for a
  2-port QCA8072 package declare only the two child PHYs (`@3`, `@4`); either
  binding-compatible package name (`qcom,qca8072-package` or the existing
  `qcom,qca8075-package` template) must be checked against the driver/schema
  during implementation. The actual PHY driver matches on `0x004dd0b2`.

### SFP cage signals

Vendor `ath8327` driver board-specific data for `d23-dk` (reversed from the
RouterOS kernel module) gives:

| Signal | GPIO | Direction / polarity | Confidence |
| --- | --- | --- | --- |
| `tx-disable` | 27 | output; active low (physical high = TX enabled); vendor raw 1 while enabled | verified |
| `mod-def0` (module detect) | 24 | input; active low (module absent high) | derived |
| `rx-los` | 25 | input; active high | derived |
| `tx-fault` | — | not connected (`-1`) | derived |
| I2C SDA | 35 | open-drain GPIO bit-bang | derived |
| I2C SCL | 34 | open-drain GPIO bit-bang | derived |

The vendor driver registers an `i2c-gpio` platform device with a two-entry
GPIO lookup table (`i2c-gpio.0`, open-drain, index 0 = SDA = GPIO35,
index 1 = SCL = GPIO34) and uses it for the SFP EEPROM/DDMI. In mainline DTS
this is an `i2c-gpio` node with `sda-gpios`/`scl-gpios` (open-drain flags) and
an `sff,sfp` node referencing it via `i2c-bus`. Attach the SFP node to the
combo PHY node (`sfp = <&sfp>` on `ethphy4`), which is what `qca807x` expects
for its `qca807x_sfp_ops` insertion/removal handling.

SFP module present in the unit at capture time was a copper RJ45 module
(OptTech OTSFP-TX). RouterOS 7.25.2 drives it at 1 Gbps full duplex and
passes traffic through it, and also passed ARP with the Archer WAN port forced
to 100 Mbit/s (`docs/sfp-routeros-diagnostics.md`), so the cage wiring and PHY
data path are functional. On OpenWrt RAM bring-up its EEPROM and `sff,sfp`
state machine were readable (I²C, module present, LOS), and the module's
internal Marvell 88E1111 PHY was detected over SFP MDIO-over-I²C
(`i2c:sfp:16`, PHY ID `0x01410cc2`) but is unbound because `CONFIG_MARVELL_PHY`
is disabled. `sfp_select_interface()` selects `PHY_INTERFACE_MODE_SGMII` from
its 1000BASE-T capability and in-tree `qca807x_sfp_insert()` accepts only
`1000BASEX`/`100BASEX`, so it is rejected with
`Incompatible SFP module inserted`.

Hardware validation on 2026-12-24 found the remaining OpenWrt no-link cause:
the SFP cage `TX_DISABLE` line on GPIO27 is physically active-low, so with
`GPIO_ACTIVE_HIGH` the SFP core drove it low and held the module transmitter
disabled. Setting `tx-disable-gpios` to `GPIO_ACTIVE_LOW` and accepting
`PHY_INTERFACE_MODE_SGMII` in `qca807x_sfp_insert()` makes the stock in-tree
driver link `sfp1` at 1 Gbps/full and pass bidirectional traffic with zero
errors; forced 100 Mbit/s copper also passes via module-side negotiation
while the host stays at 1 Gbps/full. SFP throughput measured under OpenWrt
reaches 756.9 Mbit/s push / 935.2 Mbit/s pull single-stream and ~919 Mbit/s
aggregate with 4 streams (C7 switch hairpin + OpenWrt endpoint; `iperf3` via
C7 CPU endpoint is C7-limited at 290/248 Mbit/s). The module 88E1111 remains
unbound and at its power-on `reg27=0x829c`; negative control without the
SGMII-acceptance patch still rejects the module; extra RouterOS
register/EEPROM/EEE/QCOM sequences are not required for this copper link.
`docs/sfp-routeros-behavior-spec.md` and
`docs/sfp-cleanroom-implementation.md` record the details. Physical hotplug
was RAM-validated on 2026-12-24: multiple module removals/reinsertions
produced `mod-def0`/LOS and carrier down/up transitions, EEPROM re-read on
each insert, and restored the 1 Gbps/full link with clean ping/counters. A
1000BASE-X fiber module + optical loopback is still required.

## 4. PCIe/USB and LTE

| Item | Value | Confidence |
| --- | --- | --- |
| USB controllers | `usb3@8a00000` (xHCI host) and `usb2@6000000` (xHCI host) | verified |
| USB speed | HS/USB 2.0 only; vendor DTB leaves USB3 SS PHY disabled | verified |
| miniPCIe modem | Quectel EP06-E, USB `2c7c:0306`, MBIM | verified |
| miniPCIe controller | `usb3@8a00000` path (EP06 on USB bus 1) | verified |
| USB-A controller | second xHCI (`60f8800.usb`/`6000000.usb`, usb3 bus); 8 GB vfat flash enumerated, mounted, wrote and unmounted cleanly | verified on 6.18 RAM bench (2026-12-24) |
| USB power enable | GPIO44, active low power-off (drive high to enable) | verified on 6.18 RAM bring-up |
| miniPCIe power enable | GPIO51, active low power-off (drive high to enable) | verified on 6.18 RAM bring-up |
| LTE/modem reset | GPIO49, active-high reset (drive low to release) | verified on 6.18 RAM bring-up |

Vendor DTB names GPIO44/51 `usb-power-off` and `mpcie-power-off` with
active-low flags. Existing upstream hAP ac³ LTE6 DTS hogs both lines
output-high with `GPIO_ACTIVE_HIGH`; driving both high enables power.

GPIO49 is not described in the vendor `leds-rb` node, but the hAP ac³ LTE6
board default identifies it as LTE reset: RouterBoot leaves it output-high
(reset asserted), which prevents the EP06 from enumerating. Hogging GPIO49
output-low (`GPIO_ACTIVE_HIGH`, line `LTE reset`) lets the EP06 enumerate on
the `usb3` host controller at ~5 s: `2c7c:0306`, four `option` serial ports
(AT on `ttyUSB2`), `cdc_mbim` `/dev/cdc-wdm0` and `wwan0`. `ATI` reports
`EP06ELAR03A08M4G` and `umbim caps` succeeds.

The miniPCIe slot is USB 2.0 only (not PCIe). Enabling the USB3 SS PHY did
not affect EP06 enumeration; keep the USB2/USB3-HS setup with the SS PHY
disabled as in the vendor DTB.

Modem baseline (from the Phase 0 reconnaissance): Quectel EP06-E, firmware
`EP06ELAR03A08M4G`, currently MBIM (`AT+QCFG="usbnet",2`); no onboard eSIM
and no `sim-slot=esim`. After a RouterOS boot the modem was observed at
`AT+CFUN: 0`; OpenWrt needed `AT+CFUN=1` on the AT port before MBIM
registration succeeded (RAM-validated MBIM IPv4 data session on 2026-12-24).

## 5. Wi-Fi

| Item | Value | Confidence |
| --- | --- | --- |
| 2.4 GHz | IPQ4019 radio 0 (`a000000.wifi`), 802.11b/g/n 2×2:2 | verified |
| 5 GHz | IPQ4019 radio 1 (`a800000.wifi`), 802.11a/n/ac 2×2:2, 80 MHz | verified |
| Calibration | per-device BDFs in `hard_config/wlan_data` | verified |
| BDF slots | `data_0` (2.4 GHz) and `data_2` (5 GHz), 24128 bytes each | verified |
| Pre-cal offsets | `0x0` and `0x8000` in the original `wlan_data` layout | verified |
| Board offsets | `0x2f20` and `0xaf20` (or `data_2` offset `0x2f20`) | verified |
| BDF MAC slots | 2.4 GHz = base+2, 5 GHz = base+3 | verified |
| Calibration variant | `MikroTik-NetMetal-ac2` (upstream pattern) | derived |

Both radios probe as QCA4019 with board file API 1 (bmi IDs 0:16 and 0:17)
when the MikroTik caldata hotplug extracts the per-device BDFs. Add
`mikrotik,netmetal-ac2` to all four MikroTik branches of
`11-ath10k-caldata` (pre-cal a000000/a800000, board a000000/a800000).

## 6. GPIO LEDs, button and other lines

### LEDs (8 SoC GPIO LEDs)

All vendor DTB LED lines are active-high (`GPIO_ACTIVE_HIGH`) and come from
the `leds-rb` node (mainline uses `gpio-leds`). The front panel has eight
LEDs: **PWR** (blue), **SFP** (green), **ETH** (green), followed by five
green signal-strength bars (user-provided front-panel photo, 2026-12-21).
RouterOS's LED preset data (`nova/etc/leds/system.x3`) pairs the vendor node
`user-led` with logical `sfp1-led` and `link-act-led` with logical
`ether1-led`, which matches the SFP/ETH legends.

| Front-panel label | Vendor node | GPIO | Color | RouterOS logical name | Notes |
| --- | --- | --- | --- | --- | --- |
| `PWR` | `power-led` | 0 | blue | `power-led` | default-state keep |
| `SFP` | `user-led` | 1 | green | `sfp1-led` | SFP status/activity |
| `ETH` | `link-act-led` | 3 | green | `ether1-led` | Ethernet status/activity |
| signal 1 | `led1` | 4 | green | `led1` | modem signal bar |
| signal 2 | `led2` | 28 | green | `led2` | modem signal bar |
| signal 3 | `led3` | 29 | green | `led3` | modem signal bar |
| signal 4 | `led4` | 30 | green | `led4` | modem signal bar |
| signal 5 | `led5` | 31 | green | `led5` | modem signal bar |

The GPIO-to-function mapping was verified on 2026-12-24 by toggling all eight
GPIO LEDs: front-panel order PWR, SFP, ETH, signal 1–5 matches
`blue:power`, `green:user`, `green:link-act`, `green:signal1`..`signal5` in
sysfs. The front-panel LEDs are all SoC GPIO LEDs; the
vendor `ath8327` driver for this board skips registering its generic
`%s-sfp-led` classdev and only registers the `%s-all-leds` group, consistent
with dedicated GPIO LEDs rather than PHY LED outputs.

### Button

| Signal | GPIO | Polarity | Function |
| --- | --- | --- | --- |
| Reset button | 5 | active low | `KEY_RESTART` |

### Other vendor DTB lines

- `gps-timer` GPIO10 (active-low), `gps-reset` GPIO11 (active-low),
  `gps-pps` GPIO43 (active-low input): present in the vendor DTB but not
  referenced by the active RouterOS configuration captured here. They likely
  belong to the miniPCIe/modem/GPS option; do not claim or hog them in the
  initial DTS. **open**.
- LTE/modem reset GPIO49 is held low in the DTS as described in section 4;
  it is not listed in the vendor `leds-rb` node.
- No PoE-out control, no LCD, no NAND, no MicroSD, no eMMC, no Vreg, no
  ATtiny.

## 7. UART console

| Item | Value | Confidence |
| --- | --- | --- |
| Speed | 115200 8N1 (RouterBOOT/RouterOS `soft_config` and console) | verified |
| Controller | `serial@78af000` / `ttyMSM0` (`blsp1_uart1` label in dtsi) | verified |
| Pinmux | **conflict in offline evidence; unverified** | open |

Vendor `dtb_config` declares both UART nodes with a pinctrl group on GPIO8/9
function `blsp_uart1`; upstream hAP ac³/hAP ac²-style boards use GPIO16/17
function `blsp_uart0` for `serial@78af000`. The borrowed hAP ac³ LTE6 DTS
brought up `ttyMSM0` on GPIO16/17, and the 6.18.68 initramfs initialises
`ttyMSM0` (`78af000.serial`) with the same pinctrl, but physical serial output
was not captured. By decision 2026-12-25 physical UART validation is skipped
(outdoor unit with no accessible header; disassembly would risk the
weatherproof seals), and the board DTS omits the UART node, pinmux and
`stdout-path` rather than submitting an unverified console configuration.
`hard_config` confirms UART hardware exists (`no UART: false`); add the
console node once the header and pinmux are physically verified.

## 8. OpenWrt integration checklist (derived from spec)

- Board DTS: `qcom-ipq4019-netmetal-ac2.dts`, compatible
  `mikrotik,netmetal-ac2`, model `MikroTik NetMetal ac2`.
- Memory 256 MiB; no `stdout-path`/console node until UART pinmux is verified.
- TCSR nodes: Wi-Fi GLB, USB HS PHY host mode, ESS PSGMII, Wi-Fi NOC.
- SPI NOR on `blsp1_spi1`, pins GPIO12 (CS), GPIO13–15 (`blsp_spi0`), 24 MHz,
  16 MiB layout above; RouterBoot subpartitions and `mikrotik,minor` firmware;
  `macaddr_hard` nvmem layout.
- GPIO45 output-high hog to keep the SPI temperature sensor deselected;
  no hAP ac³ LTE6 GPIO45 antenna-switch board.d entry.
- USB: both host controllers as HS/USB2 with GPIO44 and GPIO51 output-high
  power hogs and GPIO49 output-low LTE-reset hog; EP06 on `usb3` path; USB-A
  on `usb2` path.
- Ethernet: QCA8072 package with only PHY3 and PHY4 active, PSGMII, switch
  port 4 = `ether1` (PHY3), port 5 = `sfp1` (PHY4), other switch ports
  disabled; `ether1` gets base MAC, `sfp1` base+1.
- SFP: `i2c-gpio` (SDA GPIO35, SCL GPIO34, open-drain), `sff,sfp` node with
  `tx-disable-gpios` GPIO27 active-low, `mod-def0-gpios` GPIO24 active-low,
  `los-gpios` GPIO25 active-high, no tx-fault; attach `sfp = <&sfp>` to
  `ethphy4`. Include `kmod-i2c-gpio` and `kmod-sfp` in image packages.
  RouterOS works with the copper 1000BASE-T SFP module; OpenWrt needs the
  active-low TX_DISABLE DTS flag plus qca807x SGMII acceptance (RAM-validated
  1 Gbps copper), and separate 1000BASE-X fiber validation.
- LEDs/button: `gpio-leds` for GPIO0 (blue `power`/PWR), GPIO1 (green
  `user`/SFP), GPIO3 (green `link-act`/ETH), GPIO4/28/29/30/31 (green
  signal1..5 / RouterOS `led1`..`led5`); `gpio-keys` reset on GPIO5
  active-low. Pick a non-signal LED for
  `led-boot`/`led-running`/`led-failsafe`/`led-upgrade` aliases (e.g. the
  SFP/user LED) and configure netdev triggers in board.d where appropriate.
- Wi-Fi: both `wifi0`/`wifi1` okay with `qcom,calibration-variant =
  "MikroTik-NetMetal-ac2"`; add `mikrotik,netmetal-ac2` to all four MikroTik
  branches in `11-ath10k-caldata`.
- Image: `Device/mikrotik_netmetal-ac2` based on `Device/mikrotik_nor`,
  `SOC := qcom-ipq4019`, model `NetMetal ac2`, LTE packages (MBIM/QMI/serial/
  acm per upstream target conventions) plus SFP/i2c-gpio packages; keep image
  within the 15 MiB firmware partition.
- board.d: network mapping both `ether1` and `sfp1` as LAN (or a deliberate
  documented LAN/WAN split; RouterOS default bridge contains both); no
  gpio-switch entries for LTE antenna; LED defaults for the eight GPIO LEDs.
- platform upgrade: add the board to the `mikrotik_nor` sysupgrade group in
  `base-files/lib/upgrade/platform.sh` (same path as hAP ac² /
  hAP ac³ LTE6).
- Do not add any kernel patches; use existing in-tree drivers only.
