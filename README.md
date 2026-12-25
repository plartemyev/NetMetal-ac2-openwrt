# NetMetal ac² → OpenWrt

Planning and working repository for bringing first-class, upstreamable
**OpenWrt** support to the MikroTik **NetMetal ac²** (`RBD23UGS-5HPacD2HnD`,
product code `RBD23UGS-5HPacD2HnD-NM`) — for the general audience, ending in
a merged PR to `openwrt/openwrt` and a Table of Hardware page.

## Status

- **Research: complete** (2026-12-09, read-only access, RouterOS 7.25.2).
- **Flash backup: complete** (2026-12-21) — full 16 MiB dump and real
  `dtb_config` obtained over netboot, verified by repeat-read hash; raw dumps
  are stored offline only (not committed).
- **Hardware spec and clean-room patch: complete** (2026-12-21, offline) —
  sanitized spec in `docs/hardware-spec.md`; board-support patch against
  OpenWrt snapshot in `patches/openwrt-0001-ipq40xx-add-support-for-MikroTik-NetMetal-ac2.patch`.
- **Snapshot build: complete** (2026-12-22, Linux 6.18.68) — initramfs and
  sysupgrade images built and fit the 15 MiB firmware partition.
- **Production patch set rebased, built and RAM-validated** (2026-12-25) —
  final four-patch set applied to current OpenWrt master
  `b2814cd0330c6abfaced142e64fa17e1687535de` (Linux 6.18.68, `r1-b2814cd033`):
  board support (no UART; watchdog enabled), `qca807x` SGMII copper-SFP
  carry moved to generic pending `716-...` (`openwrt-0002-generic-...`),
  `rb-spi-ts` carry (`980-...`), and local EP06 `comgt`/`gcom` CFUN=1
  hotplug carry. Clean production images (no test overlay/packages):
  initramfs 8,044,724 B (SHA-256 `61e17128...be0703c`), sysupgrade and
  sysupgrade-v7 8,520,252 B (SHA-256 `a25fb2ff...eed6a50` /
  `a6f8577b...9eb0e3ed`), manifest 138 packages including `comgt`/`chat`,
  fitting the 15 MiB firmware partition with ~7.2 MB headroom. RAM
  verification via netboot with a private config-only overlay (no flash
  writes): production procd watchdog path (`ubus call system watchdog`
  running, timeout 30 s, frequency 5 s), `sfp1` 1 Gbps/full with clean
  counters, `rb_spi_ts` `in0` VAUX ~50.5 V / board ~14.6 °C with unchanged
  MTD hashes, both Wi-Fi APs up, LTE MBIM IPv4 connectivity (DNS, ping,
  HTTP/HTTPS 204), and cold-modem recovery (forced `AT+CFUN=0` + USB
  re-enumeration -> shipped hotplug helper logged `AT+CFUN=1 applied`, MBIM
  WAN recovered automatically in ~20 s). RouterOS was restored with
  `boot-device=nand-if-fail-then-ethernet` and `lte1` at `AT+CFUN=1`.
  Details/hashes: `docs/production-image-validation.md`; remaining gates:
  flash boot/cold boots, sysupgrade/failsafe, Netinstall recovery, reset
  button, laptop Wi-Fi retest, fiber loopback and eSIM.
- **RAM bring-up: complete** (2026-12-22, netbooted initramfs) — flash/MTD
  reads, GPIO, Ethernet, both Wi-Fi radios with per-board BDFs, LTE modem
  enumeration/AT/MBIM control and LEDs/keys verified; UART node omitted from
  the board DTS (physical header/pinmux not verified). RouterOS
  baseline confirms the copper SFP module links at 1 Gbps full duplex and
  passes traffic (`docs/sfp-routeros-diagnostics.md`); the copper SFP issue
  was later resolved (next bullet), while fiber 1000BASE-X validation remains
  pending. Flash install and remaining physical/recovery checks pending.
- **SFP copper bring-up: RAM hardware-validated** (2026-12-24) — isolated
  offline RE of RouterOS 7.25.2 `ath8327.ko`/`phy_helper.ko` produced the
  sanitized behavioral spec `docs/sfp-routeros-behavior-spec.md` (RouterOS
  leaves the module 88E1111 untouched; cage `TX_DISABLE` on GPIO27 is
  physically active-low). The clean-room implementation fixed the DTS
  `tx-disable-gpios` polarity and added only SGMII acceptance to
  `qca807x_sfp_insert()` (`patches/openwrt-0002-generic-add-QCA8072-copper-SFP-support.patch`,
  `docs/sfp-cleanroom-implementation.md`). RAM-validated on the clean build:
  `sfp1` links at 1 Gbps/full, bidirectional traffic passes with zero errors,
  forced 100 Mbit/s copper renegotiation still passes traffic with the host
  at 1 Gbps, and `sfp1` down/up toggles TX_DISABLE and recovers; the module
  88E1111 stays unbound/default (`reg27=0x829c`). Negative control without
  the SGMII patch still rejects the module as expected; SFP throughput
  measured 756.9 Mbit/s push / 935.2 Mbit/s pull single-stream and ~919
  Mbit/s both ways with 4 streams (C7 switch hairpin, OpenWrt endpoint;
  iperf3 via C7 CPU endpoint 290/248 Mbit/s, C7-limited). Physical hotplug
  was RAM-validated on 2026-12-24: multiple module removals/reinsertions
  produced mod-def0/LOS and carrier transitions, EEPROM re-read on each
  insert, and restored the 1 Gbps/full link with clean traffic and counters.
  Fiber 1000BASE-X loopback remains pending
  (`docs/sfp-openwrt-research.md`). Upstream scouting and the
  maintainer-style review are recorded in `docs/sfp-upstream-scouting.md`;
  RAM verification on Linux 7.4 confirmed unmodified upstream `qca807x`
  accepts and links the module once `config_init` ordering is accounted for,
  so the SGMII acceptance patch is not needed upstream (a separate
  boot-present-module `config_init` ordering issue was observed).
- **Expanded RAM validation: complete for the board-only checks** (2026-12-24,
  netbooted snapshot initramfs with a private test overlay: WPA2 AP on both
  radios, static management LAN, MBIM LTE profile). Ether1 iperf3: single
  stream 669 Mbit/s devVM→OpenWrt (90 retrans) / 940 Mbit/s reverse, 4-stream
  596/940 Mbit/s, zero error counters. LTE EP06-E MBIM data session came up
  (needed `AT+CFUN=1` after RouterOS left the modem at CFUN=0); registered
  home, IPv4 default route, DNS and HTTP/HTTPS connectivity checks pass. An
  802.11n 1×1 phone client associated to both APs: 5 GHz VHT80 ~88–117 Mbit/s
  both ways; 2.4 GHz HT20 ~43–54 Mbit/s uplink / ~10 Mbit/s downlink with
  retransmits (laptop retest pending). USB-A mass storage enumerated, mounted
  and passed a write test; all eight LEDs were toggled and the front-panel
  mapping confirmed (POWER, SFP, ETH, SIGNAL1–5). Flash install, 10 cold
  boots, sysupgrade/failsafe, Netinstall recovery, reset button, fiber
  loopback, laptop Wi-Fi retest and eSIM remain pending; physical UART
  validation is skipped and UART is omitted from the board DTS. No flash
  writes were performed; RouterOS was restored.
- **LTE / miniPCIe / thermal RAM validation: complete for the installed
  SIM/network** (2026-12-24, netbooted snapshot initramfs with a private
  test-only DTB variant, no flash writes): EP06-E MBIM IPv4 data works with
  APN `internet.yota`; APN/PIN handling, roaming policy, band masks and cell
  locks were exercised. The home PDN is IPv4-only (`ipv4v6` negotiates IPv4
  only, `ipv6` bearer fails), the SIM has no PIN and rejects enabling one,
  and only the serving B1 EARFCN 200 PCI 58 cell is campable (B8/other B1
  neighbours fail registration, B3 absent). Throughput on this weak B1 cell
  is ~7–21 Mbit/s DL / ~3–5 Mbit/s UL with high run-to-run variance,
  similar to RouterOS. miniPCIe power (GPIO51) and reset (GPIO49) paths were
  hardware-validated via USB disconnect/re-enumeration in ~7 s; the modem
  returns at `AT+CFUN=0`, so local carry patch `openwrt-0004` adds an
  automatic `AT+CFUN=1` hotplug trigger for production (not part of the
  upstream board patch; `gcom`-based helper RAM-validated 2026-12-25, see
  production bullet and `docs/production-image-validation.md`).
  A 1 h 4-core load + LTE ping/HTTP test passed: load ~4.1, ath10k temps
  max 35/32 °C, no throttling/oops, 3622/3622 pings, 12/12 HTTP 204 checks
  (`docs/lte-ram-validation.md`). eSIM and IPv6/roaming attach validation
  remain pending; RouterOS was restored.
- **RB SPI sensor: clean-room spec + hwmon driver RAM-validated**
  (2026-12-24, netbooted snapshot initramfs, no flash writes) —
  `docs/rb-spi-ts-behavior-spec.md` records the ADS7846/TSC2046-compatible
  9-byte batch frame, per-channel framing, channel map and scaling. The
  upstream series (`patches/linux-0001-*` binding, `patches/linux-0002-*`
  minimal hwmon driver) and separate OpenWrt carry (`patches/openwrt-0003-*`,
  generic pending kernel patch + config + DTS CS1/GPIO45 wiring) were
  validated: `hwmon0` `rb_spi_ts` reports `in1_input` 0 (unconnected VBATT),
  `in2_input` 50.4–50.5 V matching RouterOS health and `temp1_input`
  10.2–11.7 °C (RouterOS 12–13 °C at the final restore); 20 hwmon read
  cycles left all six MTD hashes byte-identical, GPIO45 CS1 idled high, no
  SPI errors; negative-control DTB without the sensor node/hwmon passed;
  RouterOS restored with `boot-device=nand-if-fail-then-ethernet`. The
  values above are from the earlier/reviewed-in-hw revision. The reworked
  series (vendor-only compatible, `mikrotik,vaux-lsb-microvolt`, hwmon
  doc/index/MAINTAINERS, cacheline DMA buffers, device properties, no
  private mutex) and synced OpenWrt carry were rebuilt and RAM-validated
  positive/negative on 2026-12-24: OpenWrt 6.18.68 and exact upstream 7.5
  merge-window/hwmon-next kernel (`a79543c`, hwmon-for-v7.5-rc1) both
  reported (pre-follow-up channels) `in0_input` 0 (VBATT), `in1_input`
  50.49–50.57 V and `temp1_input` 10.2–14.6 °C, 20/20 read cycles, MTD
  hashes unchanged, GPIO45 high, watchdog active 30 s and USB logs captured;
  negative-control DTBs showed no `rb_spi_ts`. No flash writes; RouterOS
  restored. Further maintainer-style review rounds (first and second recorded
  in `docs/rb-spi-ts-submission-review.md`) requested changes before posting:
  the 2026-12-25 follow-up drops the unverified `in0`/VBATT channel and
  exposes VAUX as `in0`, rejects all unsupported SPI mode bits and
  `SPI_CONTROLLER_NO_RX`/`NO_TX`/half-duplex controllers, constrains the
  binding to single-lane mode 0 and requires/bounds `spi-max-frequency` to
  the 2.5 MHz ADS7846/TSC2046 maximum (driver rejects missing/above-maximum
  clocks), adds the IIO `ti-tsc2046` rationale, corrects the
  behavior-spec/commit-message evidence wording, and updates the hwmon doc,
  cover letter, OpenWrt carry and supporting docs. Current-revision RAM
  validation passed on 2026-12-25 (7 boots, no flash writes): OpenWrt 6.18
  and exact upstream 7.5/hwmon-next positives reported `in0_label=VAUX`,
  `in0_input` 50435–50463 mV / 50504–50531 mV and `temp1_label=board`,
  `temp1_input` 11665–13110 m°C / 13110–14555 m°C with no `in1_*`/VBATT,
  20/20 reads, MTD hashes unchanged, GPIO45 high; paired RouterOS
  `/system health` 50.4–50.5 V / 14–19 °C gave implied LSB intervals
  13719–13754 (OpenWrt) and 13701–13763 (upstream) µV/LSB, both containing
  13750; negatives without sensor node exposed no hwmon, and probe
  negatives for 3 MHz/missing `spi-max-frequency` and missing
  `mikrotik,vaux-lsb-microvolt` failed probe with expected diagnostics.
  Static checks on the current series are clean (checkpatch strict, `make
  dt_binding_check` with dtschema 2026.12, dt-check-style/yamllint/
  dt-validate including missing/3 MHz frequency diagnostics,
  `rst2html`/`htmldocs`, sparse C=1/C=2, W=1 32-bit ARM built-in/module
  builds, OpenWrt 6.18 W=1 compile); the cover letter with base commit,
  testing evidence, clean-room provenance and generated-content disclosure
  is `patches/linux-0000-cover-letter-hwmon-add-mikrotik-rb-spi-ts.patch`.
  Plan/results: `docs/rb-spi-ts-ram-test-plan.md`,
  `docs/rb-spi-ts-upstream-scouting.md`,
  `docs/rb-spi-ts-cleanroom-implementation.md`. Remaining before posting
  (after the 7.5-rc1 window, target 7.6): rebase onto post-7.5-rc1/hwmon-next,
  regenerate the cover letter/base-commit and rerun static checks on the new
  base.
- **Verdict: feasible, but not supported by OpenWrt upstream today.**

OpenWrt has no NetMetal ac² board DTS or device entry. The work is a board
support addition on top of the existing `ipq40xx/mikrotik` target, not a new
platform port. See **[PLAN.md](PLAN.md)** for the phased plan, acceptance
criteria, runbooks, risks and rollback.

## Device baseline

Values verified on the target hardware. Serial number, IMEI, ICCID, IMSI and
SIM data are deliberately omitted.

| Item | Value |
| --- | --- |
| Board | `RBD23UGS-5HPacD2HnD` (NetMetal ac², `-NM` = no factory modem) |
| SoC | Qualcomm IPQ-4019, 4× Cortex-A7, 716 MHz nominal |
| RAM | 256 MB |
| Flash | 16 MB SPI NOR (GigaDevice GD25Q128, JEDEC `c8 40 18`; earlier teardown said Winbond W25Q128) |
| Wi-Fi 2.4 GHz | IPQ4019, 802.11b/g/n, 2×2:2, 300 Mbit/s |
| Wi-Fi 5 GHz | IPQ4019, 802.11a/n/ac, 2×2:2, 80 MHz, 867 Mbit/s |
| Ethernet | QCA8072: 1× GbE (PoE-in) + 1× SFP; independent ports, SFP currently holds a copper RJ45 module |
| Expansion | miniPCIe (USB 2.0), Micro-SIM, USB-A |
| Bootloader | RouterBOOT 7.25.2, `firmware-type ipq4000L` |
| RouterOS | 7.25.2, `wifi-qcom-ac`, device-mode `routerboard: yes` |
| Modem | Quectel EP06-E (Cat 6), fw `EP06ELAR03A08M4G`, USB `2C7C:0306`, MBIM |

## Why it is feasible

- Same IPQ4019 / RouterBOOT / NOR family as the supported hAP ac², hAP ac³
  LTE6, wAP ac LTE and SXTsq 5 ac.
- All major blocks have mainline/OpenWrt drivers: ath10k, qca8k-ipq4019,
  qca807x (including the SFP port), USB and the Quectel modem.
- Per-device Wi-Fi BDFs are already extracted from `hard_config/wlan_data`
  by the target's `11-ath10k-caldata` hotplug; the new board only needs to be
  added to the list.
- The RouterBoot `dtb_config` partition contains the board FDT. Dumping it
  from a netbooted initramfs gives the exact GPIO/PHY/SFP wiring and removes
  most reverse-engineering risk.

## Repository layout

| Path | Purpose |
| --- | --- |
| `README.md` | Overview and current status |
| `PLAN.md` | Phased porting plan, checklists, runbooks, risks |
| `COPYING`, `LICENSES/GPL-2.0` | GPL-2.0-only, same license as OpenWrt |
| `docs/hardware-spec.md` | Sanitized offline reverse-engineering hardware spec |
| `docs/sfp-routeros-diagnostics.md` | RouterOS copper-SFP diagnostics and throughput baseline |
| `docs/sfp-openwrt-research.md` | OpenWrt SFP copper bring-up research, options and test plan |
| `docs/sfp-routeros-behavior-spec.md` | Offline RouterOS copper-SFP behavioral spec (clean-room RE output) |
| `docs/sfp-cleanroom-implementation.md` | Clean-room copper-SFP implementation notes and hardware test plan |
| `docs/sfp-upstream-scouting.md` | Upstream SFP/phy_port picture, netdev review procedures and maintainer-style review |
| `docs/watchdog-ipq4019.md` | IPQ4019 KPSS watchdog DT/config/userspace notes and RAM recovery observations |
| `docs/sfp-production-plan.md` | Accepted production snapshot patch/watchdog plan and upstreaming notes |
| `docs/production-image-validation.md` | Rebased production patch set/build artifacts (hashes) and RAM validation results (2026-12-25) |
| `docs/lte-ram-validation.md` | LTE/APN/IPv6/roaming/band/cell-lock, miniPCIe power-cycle and 1 h thermal/load RAM validation |
| `docs/rb-spi-ts-behavior-spec.md` | Clean-room RB SPI temperature/voltage sensor protocol and scaling spec |
| `docs/rb-spi-ts-cleanroom-implementation.md` | RB SPI hwmon driver implementation and RAM validation record |
| `docs/rb-spi-ts-upstream-scouting.md` | Upstream hwmon/DT/SPI picture, review procedures, maintainer-style review and rebased validation plan |
| `docs/rb-spi-ts-submission-review.md` | Maintainer-style reviews (two rounds) of the prepared submission, open blockers, nits and likely maintainer questions |
| `docs/rb-spi-ts-ram-test-plan.md` | Rebased OpenWrt 6.18 and upstream 7.5/hwmon-next RAM test plan/results, VAUX calibration comparison and probe-rejection negative DTB results |
| `docs/clean-room.md` | Clean-room separation record and deliverables |
| `patches/openwrt-0001-ipq40xx-add-support-for-MikroTik-NetMetal-ac2.patch` | Clean-room OpenWrt board-support patch (no UART; watchdog enabled) |
| `patches/openwrt-0002-generic-add-QCA8072-copper-SFP-support.patch` | Generic pending 6.18 carry for QCA8072 copper-SFP SGMII acceptance (1 Gbps copper RAM-validated) |
| `patches/openwrt-0003-ipq40xx-add-rb-spi-ts-hwmon-support.patch` | OpenWrt carry for rb-spi-ts driver/binding, config and DTS CS1/GPIO45 wiring |
| `patches/openwrt-0004-ipq40xx-add-local-EP06-CFUN-trigger.patch` | Local production carry for automatic EP06-E `AT+CFUN=1` hotplug trigger (`comgt`/`gcom`) |
| `patches/linux-0000-cover-letter-hwmon-add-mikrotik-rb-spi-ts.patch` | Linux upstream series cover letter, base commit, testing evidence and generated-content disclosure |
| `patches/linux-0001-dt-bindings-hwmon-add-mikrotik-rb-spi-ts.patch` | Linux upstream DT binding + MAINTAINERS binding entry patch |
| `patches/linux-0002-hwmon-add-rb-spi-ts-driver.patch` | Linux upstream hwmon driver, hwmon doc/index, Kconfig/Makefile and MAINTAINERS doc/driver patch |

## Ground rules

- **Read-only until a full 16 MB flash backup exists.** The first unavoidable
  write is the one-time RouterBOOT `boot-device` change used for netboot.
- **Never commit** flash dumps, RouterOS exports/backups, keys, IMEI/ICCID/IMSI
  or per-device calibration data to this repository.
- Every write step must have a rollback. Netinstall is the primary recovery;
  an SPI clip + full-flash image is the last resort.
- The target is a production LTE/Wi-Fi router; schedule a maintenance window.

## License

GPL-2.0-only, the same license as OpenWrt. See [COPYING](COPYING) and
[LICENSES/GPL-2.0](LICENSES/GPL-2.0).
