# Clean-room process

The port keeps reverse engineering and implementation separated:

1. **Reverse-engineering session (offline, 2026-12-21)**
   - Inputs: the gitignored Phase 1 kit under `tmp/kit/` only (flash dump,
     `hard_config`, `soft_config`, `dtb_config`, boot-probe captures and the
     RouterOS 7.25.2 `arm` package).
   - No router commands, netboot, reboots or other hardware access were used.
   - Output: [`docs/hardware-spec.md`](hardware-spec.md), a sanitized
     behavioural specification with confidence labels and open questions.
   - Device-unique data (serial, MAC addresses, IMEI/ICCID/IMSI/SIM data,
     calibration BDFs, keys, full dumps) never leaves `tmp/kit/`.

2. **Clean-room implementation session (separate fresh agent context)**
   - Inputs: `docs/hardware-spec.md` and an upstream OpenWrt snapshot (`master`)
     source tree in `tmp/openwrt-snapshot` only (initial commit
     `56161168d7f28346aaa11e87ee225c27f3d1a9c2`, kernel 6.18; final
     production rebase/validation on `b2814cd0330c6abfaced142e64fa17e1687535de`,
     2026-12-25).
   - The implementation session is explicitly barred from `tmp/kit/`,
     `tmp/re/`, `/tmp/opencode/`, the Wi-CAT workspace, vendor binaries,
     vendor DTS text or reverse-engineering notes.
   - Output: the OpenWrt board-support patch under `patches/`.
   - No vendor code, DTS snippets or binaries are copied into the patch; all
     code follows upstream OpenWrt patterns and in-tree drivers.

3. **Integration checks (main session)**
   - Apply the clean-room patch to the upstream snapshot tree and review it
     against the spec.
   - Validated 2026-12-21: patch dry-run applies to pristine snapshot files;
     DTS preprocesses and compiles with `dtc` using the snapshot Linux 6.18.68
     `qcom-ipq4019.dtsi`, OpenWrt patches 705/707/710 and the patch-850 TCSR
     header (only the existing `/memory` unit-name warning remains, also
     present for hAP ac³ LTE6); `scripts/checkpatch.pl --strict --no-tree
     --no-signoff` reports 0 errors/warnings/checks; `sh -n` passes on all
     modified shell files; `git diff --check` is clean.
   - Integration review aligned the ETH LED label with the spec
     (`green:link-act`) and removed redundant RouterBoot address/size cells.
   - Validated 2026-12-22: full OpenWrt snapshot build (`ipq40xx/mikrotik`,
     device `mikrotik_netmetal-ac2`, commit `56161168d`, Linux 6.18.68)
     succeeded. Initial images: initramfs 8,015,148 bytes, sysupgrade
     8,454,715 bytes, sysupgrade-v7 8,454,715 bytes; built DTB contains the
     new hardware nodes, manifest includes the requested SFP/I2C/LTE packages,
     rootfs contains the board.d, caldata hotplug and upgrade changes.
     `dt-validate` still reports pre-existing OpenWrt/upstream-style schema
     warnings (legacy LED/hog node names and patched IPQ4019 nodes), not
     failures in the added SFP/I2C/PHY definitions.
   - Hardware validation in RAM (2026-12-22): fixed two integration findings
     in the snapshot DTS/patch — added `#address-cells`/`#size-cells` to
     `partition@80000` (removes RouterBoot parser warning) and added the
     output-low GPIO49 `lte-reset` hog (RouterBoot leaves GPIO49 high, which
     holds the EP06-E in reset; with the hog the modem enumerates). Rebuilt
     policy-compliant images: initramfs 8,015,436 bytes (sha256
     `4f74cf8afa2fb3e0ad64dfdc2d83719be1846da94d401ab720180781324f4d20`),
     sysupgrade-v7 8,454,715 bytes (sha256
     `984d10b9e9358fce7fd47735e3103a57425bc5a3fe38fbea6113ce9ac642d759`).
     Netbooted RAM validation passed for flash/MTD reads, GPIO hogs,
     Ethernet/PSGMII, both Wi-Fi radios with per-device BDFs, EP06-E
     enumeration with `option`/`cdc_mbim` (`ATI` and `umbim caps`), LEDs/keys
     nodes, and UART init; no new kernel patches were added. The in-tree
     `qca807x` driver rejects the copper SFP module (`SGMII` selected, driver
     accepts only `1000BASEX`/`100BASEX`), so fiber loopback validation
     remains pending.

4. **Copper-SFP reverse-engineering session (offline, 2026-12-24)**
   - Inputs: RouterOS 7.25.2 extracted ARM modules (`ath8327.ko`,
     `phy_helper.ko`, `switch.ko`, `dakota_eth.ko`, etc.), captured
     `dtb_config.dts`, existing hardware diagnostics/research docs, and
     gitignored offline captures only.
   - No router commands, hardware access, OpenWrt source changes or vendor
     source copying.
   - Output: `docs/sfp-routeros-behavior-spec.md` with register-level
     behavioral requirements (R1–R6), confidence labels, citations and
     open questions.
   - Follow-up verification corrected the conditional board path details
     (PHY4 `reg31` writers, board-gated PHY5 `reg0x0b`, PSGMII `0x288`,
     MMD7 `0x807e` absence).

5. **Copper-SFP clean-room implementation session (separate fresh agent
   context, 2026-12-24)**
   - Inputs: `docs/sfp-routeros-behavior-spec.md`, `docs/hardware-spec.md`,
     OpenWrt snapshot source tree and the existing clean-room board patch
     only.
   - Barred from `tmp/re/`, `tmp/kit/`, `tmp/sfp-bringup/`, prior test
     patches/captures, vendor binaries and vendor DTS text.
   - Outputs: `patches/openwrt-0002-generic-add-QCA8072-copper-SFP-support.patch`
     (adds kernel patch `716-net-phy-qca807x-support-copper-SFP-modules.patch` in
     `target/linux/generic/pending-6.18/`; originally `713-...` under
     `ipq40xx/patches-6.18/`, moved during the 2026-12-25 production rebase)
     and `docs/sfp-cleanroom-implementation.md`; board patch updated with the
     hardware-verified active-low `tx-disable-gpios`.
   - Validation: inner and outer patches pass `checkpatch.pl --strict
     --no-tree --no-signoff`; clean full snapshot build succeeded. RAM boot
     on 2026-12-24 validated 1 Gbps/full SFP link, bidirectional traffic
     with zero errors, forced 100 Mbit/s copper traffic, and `sfp1` down/up
     recovery. Negative control without the SGMII acceptance patch rejected
     the module (`Incompatible SFP module inserted`, SFP state error,
     `tx_disable:1`, no carrier). Throughput under OpenWrt: `iperf3` via C7
     CPU endpoint 290/248 Mbit/s (C7-limited); C7 switch hairpin + OpenWrt
     endpoint single-stream 756.9 Mbit/s push / 935.2 Mbit/s pull and
     4-stream aggregate ~919 Mbit/s both ways, zero error counters (SFP
     counters verified). Creating a temporary second DSA bridge (`br-sfp`)
     caused unicast forwarding loss and required a power cycle; keep a
     single-bridge layout. Physical hotplug was RAM-validated on 2026-12-24:
     multiple module removals/reinsertions produced `mod-def0`/LOS and
     carrier down/up transitions, EEPROM re-read on each insert, and restored
     the 1 Gbps/full link with clean ping/counters. Router returned to
     RouterOS with no flash writes; fiber 1000BASE-X loopback remains pending.
   - Expanded RAM validation bench (2026-12-24, netbooted snapshot initramfs
     with a private test overlay): Ether1 iperf3 669/940 Mbit/s single-stream
     (devVM→OpenWrt / reverse; ingress with 90 retrans) and 596/940 Mbit/s
     4-stream, zero error counters; EP06-E MBIM IPv4 data session (needed
     `AT+CFUN=1` after RouterOS left the modem at CFUN=0), default route, DNS
     and HTTP/HTTPS checks pass; Wi-Fi APs up on both radios with WPA2-PSK and
     an 802.11n 1×1 phone client associated (5 GHz VHT80 ~88–117 Mbit/s both
     ways; 2.4 GHz HT20 ~43–54 Mbit/s uplink / ~10 Mbit/s downlink with
     retransmits, laptop retest pending); USB-A mass storage mounted/write
     tested; all eight LEDs toggled and panel mapping confirmed; SFP copper
     hotplug validated. No flash writes were performed.

6. **RB SPI sensor reverse-engineering session (offline, 2026-12-24)**
   - Inputs: the gitignored RouterOS 7.25.2 `ts.ko` module disassembly and
     the real `dtb_config`/hardware spec; no vendor source is available.
   - No vendor code/comments copied; output is the sanitized behavioural
     spec `docs/rb-spi-ts-behavior-spec.md` covering SPI mode/framing,
     ADS7846-compatible command bytes, 12-bit sample decoding, channel map,
     scaling and shared-CS/GPIO45 constraints, with confidence labels.
   - Hardware black-box probing in the integration session verified the
     batch and per-channel ADS7846 frames, PD-bit variants and zero VBATT
     channel on the target.

7. **RB SPI sensor clean-room implementation session (2026-12-24)**
   - Inputs: `docs/rb-spi-ts-behavior-spec.md`, `docs/hardware-spec.md`,
     OpenWrt snapshot source and existing board patch only; barred from
     vendor binaries/reverse-engineering notes for copying.
   - Outputs: upstream driver/binding series
     `patches/linux-0001-dt-bindings-hwmon-add-mikrotik-rb-spi-ts.patch`
     and `patches/linux-0002-hwmon-add-rb-spi-ts-driver.patch`;
     OpenWrt carry `patches/openwrt-0003-ipq40xx-add-rb-spi-ts-hwmon-support.patch`
     (generic pending kernel patch `980-hwmon-rb-spi-ts.patch`, config,
     board DTS node/CS1/hog removal); implementation/validation record
     `docs/rb-spi-ts-cleanroom-implementation.md`.
   - Validation (main session, historical earlier-revision ABI): checkpatch
     clean for driver/binding, dt-validate clean for the new node, clean
     snapshot build, RAM boot positive run (hwmon `rb_spi_ts`: in1_input 0,
     in2_input 50.4–50.5 V, temp1_input 10.2–11.7 °C; MTD hashes unchanged
     across 20 read cycles; GPIO45 CS1 high idle; no SPI errors),
     negative-control DTB boot (no sensor node/hwmon, hashes unchanged, hog
     high) and reboot back to RouterOS; no flash writes. Current-revision
     RAM revalidation completed 2026-12-25 (positive/negative both kernels,
     paired RouterOS health/VAUX comparison and probe-rejection negative
     DTBs; details in `docs/rb-spi-ts-ram-test-plan.md`).

8. **Production image finalization (main integration session, 2026-12-25)**
   - Rebased the final four OpenWrt production patches onto current
     `openwrt/openwrt` master `b2814cd0330c`; moved the `qca807x` SGMII
     acceptance carry to `target/linux/generic/pending-6.18/716-...` via
     `patches/openwrt-0002-generic-...`, kept the `rb-spi-ts` generic
     pending carry, omitted UART, and added the local EP06 `comgt`/`gcom`
     hotplug CFUN=1 carry.
   - Built clean production images with no test overlay/packages and
     netboot-RAM-validated them with a config-only private overlay: procd
     watchdog path, SFP copper link, rb-spi-ts hwmon/MTD integrity, both
     APs, LTE MBIM connectivity and cold-modem hotplug CFUN recovery all
     passed; no flash writes; RouterOS restored. See
     `docs/production-image-validation.md` for artifacts, hashes and
     results.

## Current clean-room deliverables

- `docs/hardware-spec.md` — hardware specification (reverse-engineering
  output).
- `docs/sfp-routeros-behavior-spec.md` — copper-SFP behavioral specification
  (reverse-engineering output).
- `docs/sfp-cleanroom-implementation.md` — copper-SFP implementation mapping
  and staged hardware test plan.
- `docs/clean-room.md` — this process record.
- `patches/openwrt-0001-ipq40xx-add-support-for-MikroTik-NetMetal-ac2.patch`
  — clean-room OpenWrt implementation (Phase 2/3 code; RAM-validated on
  2026-12-22, flash boot pending).
- `patches/openwrt-0002-generic-add-QCA8072-copper-SFP-support.patch` —
  clean-room copper-SFP kernel carry (minimal `qca807x` SGMII acceptance as
  generic pending patch `716-...`; clean-build RAM-validated 1 Gbps copper
  link/traffic, 100 Mbit/s copper, down/up recovery, negative control, and
  ~919 Mbit/s aggregate throughput; revalidated on the 2026-12-25 production
  build).
- `docs/rb-spi-ts-behavior-spec.md` — board SPI temperature/voltage sensor
  behavioural specification (clean-room RE output).
- `docs/rb-spi-ts-cleanroom-implementation.md` — RB SPI sensor
  implementation mapping, static checks and RAM validation evidence.
- `patches/linux-0001-dt-bindings-hwmon-add-mikrotik-rb-spi-ts.patch` and
  `patches/linux-0002-hwmon-add-rb-spi-ts-driver.patch` — Linux upstream
  binding + minimal hwmon driver series, with cover letter/base-commit,
  testing evidence and generated-content disclosure in
  `patches/linux-0000-cover-letter-hwmon-add-mikrotik-rb-spi-ts.patch`;
  pre-submission review findings in
  `docs/rb-spi-ts-submission-review.md`. The 2026-12-25 fix passes drop the
  VBATT/`in0` channel and hardcoded scaling, expose VAUX as `in0`, tighten
  SPI mode/controller validation, require/bound `spi-max-frequency` to the
  2.5 MHz ADS7846/TSC2046 maximum, add the IIO `ti-tsc2046` rationale and
  record the VAUX calibration-provenance RAM comparison in
  `docs/rb-spi-ts-ram-test-plan.md`; static checks are clean and
  current-revision RAM validation passed on 2026-12-25 (positive/negative
  both kernels, paired RouterOS `/system health` vs hwmon VAUX measurements
  yielding implied LSB 13719–13754 / 13701–13763 µV/LSB, both containing
  13750, and probe-rejection negative DTBs for 3 MHz/missing
  `spi-max-frequency` and missing `mikrotik,vaux-lsb-microvolt`); the
  post-7.5-rc1 rebase remains pending.
- `patches/openwrt-0003-ipq40xx-add-rb-spi-ts-hwmon-support.patch` —
  separate OpenWrt carry patch adding generic pending kernel patch
  `980-hwmon-rb-spi-ts.patch`, config and board DTS sensor/CS1 wiring
  (RAM-validated positive/negative and probe-rejection negative DTBs on the
  current revision 2026-12-25; compiles cleanly with W=1; no flash writes;
  rebased production build revalidated 2026-12-25).
- `patches/openwrt-0004-ipq40xx-add-local-EP06-CFUN-trigger.patch` — local
  production carry adding `comgt`/`chat` and the board/USB-ID-guarded
  `10-ep06-cfun` hotplug helper (validated with `gcom` on the rebased
  production image 2026-12-25; cold-modem `AT+CFUN=0` + USB re-enumeration
  recovered LTE automatically).
- `docs/production-image-validation.md` — production rebase/build artifact
  hashes and RAM validation record (2026-12-25).

## Hardware verification still required

RAM bring-up validated the probing/control baseline (including LTE modem
enumeration and MBIM caps) and copper SFP operation (1 Gbps/full, traffic,
forced 100 Mbit/s copper, down/up recovery, negative control without SGMII
acceptance, and ~919 Mbit/s aggregate throughput bench). The 2026-12-24 RAM
bench added Ether1 iperf3, MBIM LTE IPv4 data connectivity, dual-band WPA2 AP
operation with a phone client, USB-A mass-storage mount/write, LED-to-label
mapping, and physical SFP hotplug recovery. The 2026-12-25 production rebase
and RAM validation (`docs/production-image-validation.md`) revalidated the
final patch set on OpenWrt master `b2814cd0330c`: production procd watchdog
path, SFP copper link, rb-spi-ts hwmon with unchanged MTD hashes, both APs,
and LTE MBIM connectivity plus cold-modem `AT+CFUN=1` hotplug recovery with
the shipped `gcom` helper. Physical UART console validation is skipped (no
accessible header/pinmux; UART omitted from the board DTS). Still required:
reset button/failsafe behaviour, SFP fiber 1000BASE-X loopback,
laptop/11ac/DFS/WPA3 Wi-Fi validation, LTE IPv6/roaming attach and eSIM
(not available locally), sysupgrade, Netinstall recovery and flash
boot/cold-boot testing. No flash write has been done yet.
