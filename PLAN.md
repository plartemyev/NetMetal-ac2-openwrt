# Port plan: OpenWrt on MikroTik NetMetal ac²

Draft 2 — 2026-12-10 (review pass applied). Based on read-only reconnaissance of the target on
2026-12-09 (RouterOS 7.25.2, RouterBOOT 7.25.2).

## 1. Objective and definition of done

Goal: first-class, upstreamable OpenWrt support for `RBD23UGS-5HPacD2HnD`
(NetMetal ac²) for the general audience. It must boot from flash under the
factory RouterBOOT 7.25.2, keep RouterOS recoverable, merge into
`openwrt/openwrt` with review-clean code, and land with wiki documentation.

Done when:

- [ ] `openwrt-...-mikrotik_netmetal-ac2-squashfs-sysupgrade-v7.bin` boots
      from flash, 10/10 cold boots.
- [ ] ether1 (1 GbE) and SFP (independent ports) both work; the copper
      module is validated and the 1000BASE-X fiber path is tested (a single
      module + optical loopback is acceptable; state the limitation in the
      PR).
- [ ] Both Wi-Fi radios (2.4 GHz n, 5 GHz ac) work with per-device BDFs.
- [ ] The LTE modem enumerates and passes data (MBIM or QMI) with the
      default image packages.
- [ ] LEDs, reset button (incl. failsafe), USB-A and miniPCIe power work.
- [ ] `sysupgrade` preserves configuration OpenWrt → OpenWrt; failsafe is
      reachable via the reset button.
- [ ] No kernel oops/panics; the image fits the 16 MB flash with headroom.
- [ ] Board support requires no new kernel patches (existing in-tree or
      packaged drivers only). A generic `qca807x` copper-SFP quirk is a
      separate Linux/driver workstream (section 15) and must not block board
      acceptance.
- [ ] Netinstall recovery to RouterOS is tested and documented.
- [ ] PR to `openwrt/openwrt` submitted with evidence; review comments
      addressed; commit body documents install + return to stock.
- [ ] OpenWrt wiki Table of Hardware page published.
- [ ] A full 16 MB flash dump is stored offline and verified by checksum.

eSIM/`lpac` and any modem firmware upgrade are downstream extras; they are
not blockers for the upstream PR.

Non-goals: 802.11ax, 160 MHz, MU-MIMO/beamforming extras, MikroTik Nv2/CapsMan,
RouterOS/OpenWrt dual-boot, migrating the RouterOS license.

## 2. Verified hardware baseline

| Item | Value |
| --- | --- |
| Board | `RBD23UGS-5HPacD2HnD` (NetMetal ac², product `...-NM`) |
| SoC | Qualcomm IPQ-4019, 4× Cortex-A7, 716 MHz nominal |
| RAM | 256 MB |
| Flash | 16 MB SPI NOR (GigaDevice GD25Q128, JEDEC `c8 40 18`; teardown had said Winbond W25Q128) |
| Wi-Fi 2.4 GHz | IPQ4019, 802.11b/g/n, 2×2:2, 300 Mbit/s |
| Wi-Fi 5 GHz | IPQ4019, 802.11a/n/ac, 2×2:2, 80 MHz, 867 Mbit/s |
| Ethernet | QCA8072: 1× GbE (PoE-in) + 1× SFP; independent ports (SFP currently holds a copper RJ45 module → 2 usable Ethernet ports) |
| Expansion | miniPCIe (USB 2.0), Micro-SIM, USB-A |
| Bootloader | RouterBOOT 7.25.2, `firmware-type ipq4000L` |
| RouterOS | 7.25.2, `wifi-qcom-ac`, device-mode `routerboard: yes` |
| Modem | Quectel EP06-E (Cat 6), fw `EP06ELAR03A08M4G`, USB `2C7C:0306`, MBIM |
| SFP module | Copper RJ45 module currently inserted (OptTech OTSFP-TX) |

Notes:

- The product is `-NM` ("no modem"); the EP06-E is an internal miniPCIe modem.
- RouterOS reports 4 cores at 448 MHz current, 716 MHz nominal.
- Serial number, IMEI, ICCID, IMSI and SIM data are deliberately not recorded.
- The unit is a production LTE/Wi-Fi router: LTE WAN, several bridges, two
  WireGuard tunnels, three SSIDs. Reflashing means rebuilding that config.

## 3. Support gap and why the port is feasible

Mainline `ipq40xx/mikrotik` supports cAP ac, hAP ac², hAP ac³, hAP ac³ LTE6
kit, LHGG-60ad, SXTsq 5 ac, wAP ac, wAP R ac and wAP ac LTE. There is no
NetMetal ac² DTS or device entry; the 2021 OpenWrt forum thread about it has no
replies.

Feasibility rests on:

1. Same SoC family and the same RouterBOOT/NOR boot scheme as supported
   devices.
2. Existing drivers for every block: ath10k, qca8k-ipq4019, qca807x, USB and
   the Quectel modem.
3. Existing per-device BDF extraction infrastructure for MikroTik IPQ40xx.
4. The RouterBoot `dtb_config` FDT, which provides the exact board wiring.
5. Caveat: this would be the first SFP-equipped `ipq40xx` board upstream;
   expect reviewer scrutiny of the QCA8072 fiber-mode wiring and the SFP
   node. Back every node with `dtb_config` evidence.

## 4. Boot chain and flash layout

Expected 16 MB SPI NOR layout (to be confirmed from the DTB and flash dump):

| Offset | Size | Content |
| --- | --- | --- |
| `0x000000` | 512 KiB | `Qualcomm` (QSDK boot config, read-only) |
| `0x080000` | 512 KiB | `RouterBoot` (`hard_config`, `dtb_config`, `soft_config`) |
| `0x100000` | 15 MiB | `firmware` (`mikrotik,minor`) |

- RouterBOOT 7 no longer boots the historic YAFFS ELF kernel from NOR.
  OpenWrt therefore ships `-sysupgrade-v7.bin`: the kernel is an NPK inside a
  YAFFS `bootimage` (verified by inspecting the 25.12.6 hAP ac² image).
- `dtb_config` is a real FDT. The `routerbootpart` parser finds it by magic and
  exposes it as an mtd; this is the primary reconnaissance target.
- Netboot: RouterBOOT loads an ELF initramfs via BOOTP/TFTP. The stock OpenWrt
  initramfs is an ELF (verified). RouterOS may request the file as `vmlinux`.
- `soft_config/commit` quirk: after changing RouterBOOT settings from OpenWrt,
  `echo 1 > /sys/firmware/mikrotik/soft_config/commit` may be required.
- Device-mode: this unit has `routerboard: yes`; RouterBOOT settings are
  editable without physical confirmation. Re-check after any RouterOS upgrade.
- Non-RouterOS kernels are only safe on RouterBOOT ≥ 7.19.6 (MikroTik fixed
  the OpenWrt bootloop there, in 7.19.6/7.20). The target runs 7.25.2 — above
  the fix. Do not downgrade RouterBOOT; freeze RouterOS/RouterBOOT (Phase 0).

## 5. Strategy

1. Do not write flash until the full 16 MB dump exists.
2. Use a stock hAP ac² or hAP ac³ initramfs to probe the flash wiring; no
   custom build is required for the first look.
3. Derive the DTS from `dtb_config`; use hAP ac² (SoC, SPI, partitions) and
   hAP ac³ LTE6 (USB, mPCIe) as templates.
4. Bring up in RAM first, then flash.
5. Keep every step reversible; log the exact commands and results.
6. Upstream bar from day one: support must merge with existing in-tree or
   packaged drivers only — no new kernel patches. Write DTS, board.d and
   image metadata review-ready (bindings, no dtc warnings, conventions).

## 6. Phases

### Phase 0 — Preparation and safety

- [ ] Record baseline: `/system resource print`, `/system routerboard print`,
      `/system device-mode print`, `/interface print`, `/export show-sensitive`.
- [ ] Run the read-only backup tool from the `mikrotik_tools` repo:
      `poetry run python mikrotik_backup.py <router-ip>`.
- [ ] Store backups offline: config export, license info, netinstall notes.
- [ ] Pre-download the recovery set: `routeros-7.25.2-arm.npk` **and**
      `wifi-qcom-ac-7.25.2-arm.npk` (netinstall with only the base NPK gives
      RouterOS without radios on this board), the OpenWrt initramfs and
      `-sysupgrade-v7.bin` images, and `dtc`.
- [ ] Plan the config rebuild: LTE WAN/APN, bridges, WireGuard, SSIDs, firewall.
- [ ] Freeze RouterOS/RouterBOOT for the port: record RouterBOOT 7.25.2, no
      RouterOS/RouterBOOT upgrades mid-project, never downgrade RouterBOOT
      (non-ROS kernel boot needs ≥ 7.19.6).
- [ ] Schedule the maintenance window; confirm PoE/DC power and physical access.
- [ ] Rehearse the netinstall entry with zero writes: hold reset through
      power-on until RouterBOOT looks for a BOOTP server, confirm `dnsmasq`
      logs the request, release and boot RouterOS normally. The backup
      RouterBOOT loader (reset held *before* power is applied) is the
      bootloader-level fallback before the SPI clip.
- [ ] Prepare a laptop with `dnsmasq` (BOOTP/TFTP) and Ethernet; a 3.3 V
      USB-UART is strongly recommended.
- [ ] Source a cheap 1000BASE-X SFP fiber module for validation before the
      PR (the fiber path of the QCA8072 differs from copper; state tested
      module types in the PR). No second fiber device is needed for the core
      test: bring an optical loopback plug (LC/SC matched to the module).
      A full two-station fiber test needs an SFP media converter + a second
      matching module, or any SFP-capable switch/router — optional, not a
      PR blocker.
- [ ] Have a last-resort recovery kit ready: SOIC-8/16 clip + CH341A (or
      equivalent) and the full-flash restore procedure. Verify 3.3 V on all
      programmer I/O lines (classic black CH341A modules drive ~5 V) and
      program with the board unpowered. Do not plan an SPI-clip read or
      flash unless absolutely necessary; prefer Netinstall and the backup
      RouterBOOT loader.
- [ ] Do not start Phase 1 without a tested recovery plan.

Acceptance: backups verified; recovery set downloaded; netinstall entry
rehearsed; window approved; recovery kit available.

### Phase 1 — Read-only reconnaissance

Goal: obtain `dtb_config` and a full 16 MB flash dump without writing the
firmware partition. The only write is the one-time RouterBOOT boot override.

- [ ] (Recommended) Open the case, locate the UART header and capture the
      RouterBOOT boot log at 115200 8N1.
- [ ] Pre-configure the laptop NIC to `192.168.88.10/24`, connect it to
      ether1 (copper), then start `dnsmasq` BOOTP/TFTP. Example:

      sudo dnsmasq --no-daemon --listen-address=192.168.88.10 \
        --bind-interfaces -p0 --dhcp-authoritative \
        --dhcp-range=192.168.88.100,192.168.88.200 \
        --bootp-dynamic --dhcp-boot=vmlinux --log-dhcp \
        --enable-tftp --tftp-root="$(pwd)"

      Put the initramfs in the TFTP root as `vmlinux`.
- [ ] Set the one-time boot override (write #1):

      /system routerboard settings set boot-device=try-ethernet-once-then-nand boot-protocol=bootp

- [ ] Netboot the stock hAP ac² initramfs first (SPI CS GPIO54).
- [ ] If `/proc/mtd` is empty, retry with the hAP ac³ initramfs (SPI CS GPIO12).
      If probing fails confusingly, check dmesg for GPIO-hog conflicts: the
      borrowed DTS hogs pins (hAP ac² hogs GPIO2 for USB power) that may
      collide with this board's wiring.
- [ ] If flash probes, dump over SSH (adjust mtd indexes):

      cat /proc/mtd
      dd if=/dev/mtdX of=/tmp/dtb_config.bin
      dd if=/dev/mtd0 of=/tmp/full-flash-1.bin
      dd if=/dev/mtd0 of=/tmp/full-flash-2.bin
      sha256sum /tmp/dtb_config.bin /tmp/full-flash-*.bin
      scp root@192.168.1.1:/tmp/dtb_config.bin .
      scp root@192.168.1.1:/tmp/full-flash-1.bin .

- [ ] Compare the two full-flash hashes; on a mismatch re-read (the dump is
      the ultimate rollback artifact). Set a root password on the netbooted
      initramfs (`passwd`) or pipe the dump with `nc` — `scp` against the
      empty-password default is interactive-only.
- [ ] Decompile on the laptop:
      `dtc -I dtb -O dts dtb_config.bin > dtb_config.dts`.
- [ ] Extract: SPI CS/pins, UART pins, QCA8072 PHY addresses/ports, SFP I²C
      bus/pins, USB/mPCIe power GPIOs, LED/button GPIOs.
- [ ] If neither initramfs probes flash: trace the flash wiring and build a
      minimal probe DTS for netboot; use the SPI clip (board unpowered) only
      as a last resort to obtain `dtb_config` and the full dump.
- [ ] Restore RouterBOOT settings and boot RouterOS:

      /system routerboard settings set boot-device=nand-if-fail-then-ethernet

Acceptance: `dtb_config.dts` exists; the full flash dump is 16 MiB and
checksummed; the device is back on RouterOS. Do not commit raw dumps.

### Phase 2 — DTS v1

Create `target/linux/ipq40xx/dts/qcom-ipq4019-netmetal-ac2.dts`, compatible
`mikrotik,netmetal-ac2`.

- [x] `#include "qcom-ipq4019.dtsi"`, 256 MB memory; no console/stdout-path
      until UART pinmux is verified.
- [x] TCSR nodes: Wi-Fi GLB, USB HS PHY host mode, ESS PSGMII, Wi-Fi NOC.
- [x] SPI NOR: `blsp1_spi1`, pinctrl + CS from the DTB, `jedec,spi-nor`,
      16 MB partitions:
      `Qualcomm` 0x0–0x80000; `RouterBoot` 0x80000–0x100000 with
      `hard_config` (0x2000 + nvmem layout), `dtb_config`, `soft_config`;
      `firmware` 0x100000–0x1000000 with `mikrotik,minor`.
- [x] MACs from `macaddr_hard` nvmem.
- [x] USB2/USB3 PHYs and controllers; USB power GPIO hog; miniPCIe power hog;
      GPIO49 LTE-reset output-low hog.
- [x] Switch: `qca,ipq4019-qca8337n`, PSGMII ethphy, QCA8072 PHY package
      (`qcom,qca8072-package`, `qcom,package-mode = "psgmii"`), port mapping;
      ether1 label; SFP node (`sff,sfp`) + I²C; ether1/SFP are independent
      ports (no combo handling).
- [x] Wi-Fi `wifi0`/`wifi1` enabled with
      `qcom,calibration-variant = "MikroTik-NetMetal-ac2"` (the in-tree
      pattern); the per-device BDF still comes from the hotplug.
- [x] 8 LEDs (power, SFP, ETH, 5 signal), reset button, default states.
- [x] UART node/pinctrl/stdout-path intentionally omitted from the board DTS:
      the outdoor unit has no accessible UART header and the vendor
      `dtb_config` pinmux (GPIO8/9, `blsp_uart1`) conflicts with the inherited
      hAP ac³ pinmux (GPIO16/17, `blsp_uart0`). Physical UART verification is
      skipped; add the console node once the header and pinmux are verified.
- [x] `label-mac-device` and aliases.

Acceptance: `make dtbs` clean (only the upstream-existing `/memory` unit-name
warning); nodes match `dtb_config`; initramfs boots with all peripherals
probed (RAM bring-up 2026-12-22).

### Phase 3 — Image integration

- [x] Add `Device/mikrotik_netmetal-ac2` to
      `target/linux/ipq40xx/image/mikrotik.mk` using `Device/mikrotik_nor`
      and `SOC := qcom-ipq4019`. Actual package list also includes
      `kmod-i2c-gpio` and `kmod-sfp` (sketch below predates that):

      define Device/mikrotik_netmetal-ac2
          $(call Device/mikrotik_nor)
          DEVICE_MODEL := NetMetal ac2
          SOC := qcom-ipq4019
          DEVICE_PACKAGES := -kmod-ath10k-ct kmod-ath10k-ct-smallbuffers \
              kmod-usb-net-cdc-mbim umbim kmod-usb-serial-option \
              kmod-usb-acm kmod-usb-net-qmi-wwan uqmi
      endef
      TARGET_DEVICES += mikrotik_netmetal-ac2

- [x] Add `mikrotik,netmetal-ac2` to all four mikrotik case blocks in
      `target/linux/ipq40xx/base-files/etc/hotplug.d/firmware/11-ath10k-caldata`
      (pre-cal a000000/a800000 at 0x0/0x8000, board a000000/a800000 at
      0x2f20/0xaf20).
- [x] Add board defaults in `target/linux/ipq40xx/base-files/etc/board.d/`
      (`01_leds`, `02_network`; both ether1 and SFP as LAN, matching the
      RouterOS default bridge; ether1 carries PoE-in).
- [x] Build target `ipq40xx/mikrotik`, device `mikrotik_netmetal-ac2`.
- [x] Confirm both `...-initramfs-kernel.bin` and
      `...-squashfs-sysupgrade-v7.bin`; check size against the 15 MiB
      firmware partition.
- [x] `make checkpatch` / style checks.

Acceptance: images build reproducibly; the `-v7` image fits with headroom;
metadata is correct.

### Phase 4 — RAM bring-up

> **Production-LAN netboot caution (2026-12-23):** when booting the OpenWrt
> initramfs on the production LAN, use a dedicated test configuration with the
> default OpenWrt LAN DHCP server disabled. The default initramfs brings up
> `br-lan` as `192.168.1.1/24` with `dnsmasq` DHCP enabled; because the
> NetMetal's `br-lan` shares L2 with the production LAN, it can answer DHCP
> broadcasts there with bogus `192.168.1.x` offers alongside the production or
> backup router. Build/serve a dedicated netboot config (e.g. `dhcp.lan.ignore=1`)
> or isolate the port before booting on the production LAN.

- [x] Netboot the new initramfs.
- [x] Check `/proc/mtd`, dmesg for oops/warnings, PHY probe, SFP insert/remove,
      USB enumeration (sysfs; `lsusb` not in image), Wi-Fi radios, BDF files
      and MAC addresses.
- [x] Test ether1 and the SFP copper module; run `iperf3`. Ether1 1 Gbps
      link/ping verified. RouterOS baseline (2026-12-23): the copper SFP
      module links at 1 Gbps full duplex and passes traffic (~866–889 Mbit/s
      one direction, ~617–620 Mbit/s the other; see
      `docs/sfp-routeros-diagnostics.md`). RouterOS also passed L2 ARP traffic
      with Archer WAN forced to 100 Mbit/s. OpenWrt in-tree `qca807x` still
      rejects it (`Incompatible SFP module inserted`: SGMII vs
      1000BASEX/100BASEX). A test-only RAM image with an `at803x`-style
      1000BASE-X fallback patch accepts the module (`SGMII SFP module, trying
      1000Base-X fallback`) but `sfp1` stays `NO-CARRIER`; the module's
      internal Marvell 88E1111 is detected on MDIO-over-I2C but unbound
      (`CONFIG_MARVELL_PHY` off). Investigating the 100 Mbit/s RouterOS
      behaviour, module PHY mode/init and QCA8072 SerDes setup remains open;
      fiber-module test required for the 1000BASE-X path
      (`docs/sfp-openwrt-research.md`). Offline RouterOS firmware RE
      (`docs/sfp-routeros-behavior-spec.md`) and clean-room implementation
      (`docs/sfp-cleanroom-implementation.md`) resolved the copper issue: the
      cage TX_DISABLE GPIO27 is active-low, so the DTS polarity fix plus
      `PHY_INTERFACE_MODE_SGMII` acceptance in `qca807x_sfp_insert()` is
      sufficient (`patches/openwrt-0002-generic-add-QCA8072-copper-SFP-support.patch`).
      RAM-validated on the clean build: `sfp1` 1 Gbps/full with bidirectional
      traffic and zero errors, forced 100 Mbit/s copper traffic while host
      reports 1 Gbps/full, and `sfp1` down/up recovery; module 88E1111 stays
      unbound/default. Negative control without the SGMII patch rejects the
      module as expected. Throughput under OpenWrt: `iperf3` via Archer C7
      CPU endpoint 290 Mbit/s (devVM→C7) / 248 Mbit/s (C7→devVM),
      C7-limited; with C7 switch hairpin and OpenWrt endpoint single-stream
      756.9 Mbit/s push / 935.2 Mbit/s pull and 4-stream aggregate ~919
      Mbit/s both directions (SFP counters verified). Physical hotplug
      RAM-validated 2026-12-24: multiple module removals/reinsertions
      produced mod-def0/LOS and carrier down/up transitions, EEPROM re-read on
      each insert, and restored the 1 Gbps/full link with clean ping/counters.
      Ether1 iperf3 (10 s): single-stream 669 Mbit/s devVM→OpenWrt (90
      retrans) / 940 Mbit/s OpenWrt→devVM; 4-stream 596/940 Mbit/s; ether1
      error counters zero.
- [ ] Fiber-mode validation with the 1000BASE-X module + optical loopback:
      link up (disable 1000BASE-X autoneg if the loopback link stalls),
      DDMI via `ethtool -m`, LOS toggles when the loopback is pulled,
      ingress/egress counters move (frames loop back on the same port).
- [x] Test LTE modem enumeration/control and MBIM data session: Quectel
      EP06-E (`2c7c:0306`) on usb1, `option` ttyUSB0–3 (AT on ttyUSB2),
      `cdc_mbim` `/dev/cdc-wdm0` + `wwan0`; `ATI`/`AT+CGMM` and `umbim caps`
      pass. RAM bench 2026-12-24: MBIM profile from the RouterOS backup came
      up after `AT+CFUN=1` (RouterOS left the modem at CFUN=0); registered
      home, IPv4 default route, DNS and HTTP/HTTPS 204 connectivity checks
      pass. IPv6/roaming/band policy, throughput and eSIM remain Phase 6.
- [x] Wi-Fi AP validation (2026-12-24, phone client 802.11n 1×1): both
      radios up as WPA2-PSK APs; phone associated to 5 GHz (ch36 VHT80,
      150 Mbps PHY) and 2.4 GHz (ch1 HT20, 72 Mbps PHY). iperf3 5 GHz
      ~88–117 Mbit/s both ways; 2.4 GHz ~43–54 Mbit/s uplink / ~10 Mbit/s
      downlink with retransmits. Laptop retest, WPA3, 11ac 80 MHz and DFS
      validation remain pending.
- [x] USB-A mass storage (2026-12-24): 8 GB vfat flash enumerated on the
      second xHCI (usb3 bus), mounted, write test passed, clean unmount;
      re-enumerated after RAM reboot.
- [x] Visual LED mapping (2026-12-24): toggled all 8 LEDs; panel order
      POWER, SFP, ETH, SIGNAL1–5 confirmed matching sysfs `blue:power`,
      `green:user`, `green:link-act`, `green:signal1..5`.
- [x] Iterate the DTS until all blocks probe cleanly (added partition
      address/size cells and GPIO49 LTE-reset output-low hog; rebuilt images;
      dmesg warning-free with the copper SFP accepted via the qca807x patch).
- [x] Collect PR evidence as you go: RAM-boot dmesg, `/proc/mtd`, BDF files,
      MAC addresses, USB sysfs, AT/MBIM query results (device-unique values
      remain in gitignored `tmp/kit/`).

Acceptance: all blocks present; no panics; Ethernet, Wi-Fi and modem work in
RAM. 2026-12-22 RAM bring-up: probing/control baseline passes; Ethernet link
and ping pass, both Wi-Fi radios load per-board BDFs, modem enumerates and
answers AT/MBIM control; base board bring-up needed no new kernel patches.
RouterOS baseline confirms the copper SFP module works at 1 Gbps
(`docs/sfp-routeros-diagnostics.md`); the copper SFP was later RAM-validated
with the minimal polarity + SGMII-acceptance fix (above; one separate
upstreamable `qca807x` kernel patch, `patches/openwrt-0002-...`), including
physical hotplug on 2026-12-24. The 2026-12-24 RAM bench also validated
Ether1 iperf3, MBIM LTE IPv4 data connectivity, dual-band WPA2 AP operation
with a phone client, USB-A mass storage and visual LED mapping; fiber
1000BASE-X loopback, laptop/11ac/DFS/WPA3 Wi-Fi validation, reset button
and flash/recovery remain pending (physical UART validation skipped; UART
omitted from the board DTS).

### Phase 5 — Flash and validate

- [ ] Re-verify the full flash dump and SHA-256.
- [ ] `sysupgrade -n /tmp/...-squashfs-sysupgrade-v7.bin`.
- [ ] If the flash is ignored:
      `echo 1 > /sys/firmware/mikrotik/soft_config/commit`.
- [ ] Reboot; verify the image boots from flash.
- [ ] Capture flash-boot dmesg and the sysupgrade log for the PR.
- [ ] Run the test matrix (section 9); 10 cold boots.

Acceptance: stable flash boot; test matrix pass; flashing verification
matrix in Phase 8 passes. The Netinstall recovery test moved to Phase 8 so
Phase 6 does not need a second reflash.

### Phase 6 — LTE and eSIM

Modem enumeration and data are upstream-PR requirements; eSIM (`lpac`) and
any modem firmware upgrade are downstream extras and can follow the PR.

- [x] Determine the modem mode. It is currently MBIM
      (`AT+QCFG="usbnet",2`), stored in modem NVRAM; the RAM bench used MBIM
      via `cdc_mbim`/`umbim` successfully, so keep MBIM for the default image.
      Switching to QMI (`AT+QCFG="usbnet",0`) would persist and require
      setting it back before any RouterOS rollback; not needed.
- [x] Verify the AT/DM serial ports enumerate via `kmod-usb-serial-option`
      (`option.c` carries a `QUECTEL_PRODUCT_EP06` entry for `2C7C:0306`);
      verified ttyUSB0–3 with AT on ttyUSB2. Fallback: `usbserial` `new_id`
      with the VID:PID.
- [x] Configure the APN, IPv4/IPv6, roaming and band policy; test throughput.
      RAM-validated (2026-12-24): APN `internet.yota` IPv4 data, APN/PIN
      handling, roaming policy, band masks and cell locks; the PDN is
      IPv4-only (`ipv4v6` negotiates IPv4, `ipv6` fails the bearer) and no
      roaming network or usable alternate cell exists locally (only B1
      EARFCN 200 PCI 58 campable). Throughput ~7–21 Mbit/s DL / ~3–5 Mbit/s
      UL on the weak B1 cell, similar to RouterOS. miniPCIe GPIO51/49
      power-cycle/reset validated; the EP06 returns at `AT+CFUN=0` (also
      after RouterOS), so OpenWrt needs an automatic `AT+CFUN=1` trigger
      before MBIM registration. Local production carry patch
      `patches/openwrt-0004-ipq40xx-add-local-EP06-CFUN-trigger.patch` adds
      `comgt`/`chat` and a board/USB-ID-guarded `10-ep06-cfun` usbmisc
      hotplug script; it is intentionally separate from the upstream board
      patch. The `gcom`-based helper was RAM-validated on the 2026-12-25
      rebased production image (cold modem `AT+CFUN=0` + USB re-enumeration
      -> helper logged `AT+CFUN=1 applied`, MBIM WAN recovered
      automatically). Details in `docs/lte-ram-validation.md` and
      `docs/production-image-validation.md`.
- [ ] eSIM: use a physical eUICC card (the board has no onboard eSIM and no
      `sim-slot=esim`). Install `lpac` (2.3.0 in 25.12) and use the AT backend
      on the modem AT port; provision with ether1 as the internet path.
- [ ] Only if eSIM fails on `03A08`: plan an EP06 firmware upgrade to
      `>= EP06ELAR04A22M4G` with QFirehose (backup, stable power, USB direct).
      RouterOS cannot update this modem (`Firmware update is not supported on
      this device`).

Acceptance: LTE data stable; eSIM profile provisions/activates/reboots (if a
physical eUICC is available); the firmware procedure is documented.

### Phase 7 — Upstreaming

- [x] Rebase onto latest `openwrt/openwrt` snapshot (`master`); rebuild and
      re-verify the images. Finalized production patch set rebased to
      `b2814cd0330c6abfaced142e64fa17e1687535de` (2026-12-25, Linux 6.18.68),
      built cleanly and RAM-validated (including LTE MBIM and cold-modem
      CFUN recovery); see `docs/production-image-validation.md`. The
      copper-SFP carry now lives in `target/linux/generic/pending-6.18/716-...`
      via `patches/openwrt-0002-generic-...`.
- [ ] House convention: one `ipq40xx: add support for MikroTik NetMetal ac2`
      commit containing DTS, image entry, board.d and the caldata hotplug;
      separate commits only for shared target infrastructure changes (if any).
- [ ] Commit body per house style: hardware description, flash layout,
      Installation (RouterBOOT `try-ethernet-once-then-nand`, netboot the
      initramfs, `sysupgrade -n` the `-v7` image), Return to stock
      (Netinstall), test evidence.
- [ ] `Signed-off-by` (DCO); clean under `scripts/checkpatch.pl --strict`.
- [ ] Evidence bundle: RAM + flash dmesg, `/proc/mtd`, BDF extraction proof,
      MACs, iperf3 on ether1 and SFP copper, SFP fiber loopback counters
      (state the loopback limitation honestly in the PR), Wi-Fi both bands,
      LTE data session, LED/button behaviour, sysupgrade and
      config-preservation logs, cold boots.
- [ ] Open the PR on the GitHub mirror; ping the `target/ipq40xx`
      maintainers; address review comments.
- [ ] Publish the OpenWrt wiki Table of Hardware page (install, recovery,
      serial pinout, photos); cross-link from the PR description.

Acceptance: PR merged (or review-ready with all comments addressed); ToH
page live; the device appears in the firmware selector automatically.

### Phase 8 — Recovery and rollback

- [ ] Netinstall RouterOS from flashed OpenWrt: reset-button boot, serve
      `routeros-7.25.2-arm.npk` and `wifi-qcom-ac-7.25.2-arm.npk`, complete
      Netinstall, and verify RouterOS boots with Wi-Fi, license, device-mode
      (`routerboard: yes`) and RouterBOOT 7.25.2 unchanged. Restore the
      `config.rsc` export and verify LTE, Ethernet, Wi-Fi and tunnels.
- [ ] Repeat Netinstall from a failed-boot state if one occurs naturally;
      otherwise verify the reset-button Netinstall entry is reachable again
      after a reboot without writing flash.
- [ ] Verify the backup RouterBOOT loader entry (reset held before power) as
      the bootloader-level fallback before considering the SPI clip.
- [ ] If OpenWrt fails to boot: netboot the initramfs, inspect/reflash the
      sysupgrade image, or Netinstall RouterOS.
- [ ] Full-flash restore via SPI clip is a last resort only: do not perform
      a routine read/flash rehearsal. Use it only if Netinstall and the
      backup RouterBOOT loader cannot recover the unit; restore the verified
      16 MiB dump to the unpowered board, verify the whole-dump checksum and
      RouterBOOT area byte-for-byte, then confirm RouterOS boots.
- [ ] After recovery, re-flash the OpenWrt sysupgrade image if OpenWrt is
      the desired end state.

#### Flashing and recovery verification matrix

Common preconditions: full 16 MiB dump verified and stored offline (not in
git), RouterOS config export/license/recovery NPKs available, RouterBOOT
7.25.2 frozen, maintenance window approved, and serial console available if
possible. Record RouterBOOT state (`/system routerboard print` in RouterOS),
`/proc/mtd`, image SHA-256 and dmesg for each write method; keep device-unique
data out of git.

| ID | Method / entry state | Procedure | Pass criteria | Fallback |
| --- | --- | --- | --- | --- |
| M1 | RAM-only netboot from RouterOS | Set `boot-device=try-ethernet-once-then-nand` + `boot-protocol=bootp`, serve initramfs as `vmlinux` over BOOTP/TFTP | Initramfs boots; `/proc/mtd`, DTB and all peripherals probe; no flash writes | Reboot to RouterOS; restore `boot-device=nand-if-fail-then-ethernet` |
| M2 | Primary install from initramfs | `sysupgrade -n ...-squashfs-sysupgrade-v7.bin`; commit `soft_config` if flash is ignored; reboot | OpenWrt boots from flash; 10/10 cold boots (DC and PoE); expected `/proc/mtd`; image fits partition | Netboot initramfs and reflash, or Netinstall |
| M3 | OpenWrt → OpenWrt sysupgrade | `sysupgrade` preserving config, then `sysupgrade -n`; test failsafe via reset button | Config preserved; clean boot; failsafe reachable at 192.168.1.1; `led-failsafe` behaves | Failsafe or initramfs reflash, or Netinstall |
| M4 | Legacy non-v7 image / unsupported check | Do not install `-sysupgrade.bin` on RouterBOOT v7 as a normal method; document it as unsupported and verify only the `-v7` image is used | Install instructions and wiki explicitly require `sysupgrade-v7.bin` on RouterBOOT v7 | Use `-v7` image |
| M5 | Return to stock via Netinstall | Reset-button RouterBOOT entry; serve both RouterOS NPKs; Netinstall; verify stock boot; restore config; re-check license/device-mode/RouterBOOT version | RouterOS + Wi-Fi package boot; license valid; RouterBOOT 7.25.2 unchanged; config restored; LTE/Wi-Fi/tunnels work | Repeat Netinstall; backup RouterBOOT loader |
| M6 | Backup RouterBOOT loader | Reset held before power per manual; load loader; Netinstall or repair main loader | Loader reachable or procedure confirmed per manual; unit recovers without SPI clip | SPI clip restore (last resort) |
| M7 | SPI clip full-flash restore (last resort) | Only if M5/M6 fail and unit is otherwise unrecoverable: board unpowered, 3.3 V verified, restore 16 MiB dump, verify checksum/RouterBOOT bytes | Byte-for-byte restore and RouterOS boot | None (final recovery) |

SPI-clip policy: the clip is a rescue-only tool, not a routine verification
step; do not perform an SPI-clip read or flash unless absolutely necessary.

Acceptance: Netinstall recovery documented and rehearsed; SPI-clip restore
documented as last resort only; verification matrix results and recovery
times recorded without device-unique data.

## 7. Wi-Fi plan

- Hardware: 5 GHz 802.11a/n/ac 2×2:2, 20/40/80 MHz, 867 Mbit/s PHY; 2.4 GHz
  802.11b/g/n 2×2:2, 300 Mbit/s. No 802.11ax, 160 MHz or 6 GHz.
- OpenWrt: ath10k / ath10k-ct (QCA4019) supports 802.11ac and DFS. Mainline
  ath10k does not expose the Wave-2 MU-MIMO/beamforming extras; expect
  hAP ac²-class performance.
- Calibration: the target's `11-ath10k-caldata` extracts the per-device BDFs
  from `hard_config/wlan_data` (pre-cal at 0x0/0x8000, board at 0x2f20/0xaf20;
  a000000 = 2.4 GHz, a800000 = 5 GHz). Add `mikrotik,netmetal-ac2` to all
  four case blocks and set `qcom,calibration-variant` in the DTS as the
  in-tree boards do.
- If the BDF extraction is missing, the driver may fall back to a generic BDF;
  Wi-Fi can still work but calibration/regulatory limits may be wrong. Verify
  `dmesg` and the generated `board-ahb-*.wifi.bin`.
- Test 2.4 GHz (20/40 MHz, WPA2/WPA3), 5 GHz (20/40/80 MHz, DFS channels),
  throughput and stability.

## 8. LTE and eSIM plan

Modem facts:

- Quectel EP06-E, LTE Cat 6, miniPCIe USB 2.0.
- Current firmware `EP06ELAR03A08M4G`; USB `2C7C:0306`.
- Currently MBIM (`AT+QCFG="usbnet",2`); this is persistent in modem NVRAM.
- The EP06 accepts the SIM logical-channel test commands `AT+CCHO=?` and
  `AT+CGLA=?` (`OK`), which the LPA needs.
- `/interface/lte/firmware-upgrade` reports "Firmware update is not supported
  on this device"; RouterOS cannot upgrade this modem.

OpenWrt:

- MBIM path: `kmod-usb-net-cdc-mbim` + `umbim` (or ModemManager).
- QMI path: switch to `AT+QCFG="usbnet",0`, reboot, then `kmod-usb-net-qmi-wwan`
  + `uqmi`/ModemManager.
- Include `kmod-usb-serial-option` and `kmod-usb-acm` for the AT ports.

eSIM:

- There is no onboard eUICC. Use a physical eSIM card (Micro-SIM form factor or
  a nano card with a reliable adapter) or solder an MFF2 eUICC.
- `lpac` 2.3.0 is packaged in OpenWrt 25.12. Use the AT backend on the modem
  AT port, with ether1 as the internet path for SM-DP+ provisioning.
- Test: `esim-id`, profile download, activate, delete, reboot persistence.
- If the current firmware cannot manage the eUICC, upgrade the modem to
  `>= EP06ELAR04A22M4G` with QFirehose. Treat this as a separate, risky task:
  stable power, USB direct, backup/rollback plan.

## 9. Test matrix

| Area | Test | Pass criterion |
| --- | --- | --- |
| Boot | 10 cold boots, DC and PoE | Always boots OpenWrt |
| Ethernet | 1G link, iperf3 both directions | Line-rate, no errors |
| SFP | Copper RJ45 module, 1000BASE-X fiber module + optical loopback, DDMI | Link up + looped traffic, no I²C errors; two-station iperf3 if a partner device is available |
| Wi-Fi 2.4 | 20/40 MHz, WPA2/WPA3, clients | Association + stable throughput |
| Wi-Fi 5 | 20/40/80 MHz, DFS, WPA2/WPA3 | Association + stable throughput |
| LTE | MBIM/QMI, APN, IPv4/IPv6, CA | Stable data, expected throughput |
| eSIM | Provision/activate/delete/reboot | Profile persists, data works |
| LEDs | All 8 LEDs | Correct functions |
| Reset | Button | Reboot/failsafe as configured |
| Failsafe | Reset button → failsafe mode | Failsafe reachable at 192.168.1.1 |
| Sysupgrade | OpenWrt → OpenWrt | Config preserved, clean boot |
| USB-A | Storage device | Enumerates and mounts |
| miniPCIe | Modem power cycle | Modem returns after reboot |
| Thermal | 1 h load | No throttling/oops |

RAM bench status (2026-12-24): Ethernet, copper SFP + physical hotplug,
USB-A mass storage, all 8 LEDs, LTE MBIM IPv4 data/APN/policy/throughput,
miniPCIe power-cycle and 1 h thermal/load were exercised; both Wi-Fi bands
associated and passed traffic with a phone client (laptop retest pending).
Boot/cold-boots, failsafe, sysupgrade, reset button, fiber 1000BASE-X
loopback, IPv6/roaming attach (not available locally) and eSIM tests remain;
physical UART validation is skipped and UART is omitted from the board DTS;
see `docs/lte-ram-validation.md`.

## 10. Risks and mitigations

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Wrong flash layout/partition write | Bricked RouterBOOT | Full flash dump first; `dtb_config`; RAM bring-up before flash; SPI clip recovery |
| RouterBOOT v7 flash/netboot incompatibility | No boot | Use `-sysupgrade-v7.bin`; serial console; soft_config commit; Netinstall |
| RouterBOOT downgrade below 7.19.6 | Bootloop on non-ROS kernels | Freeze RouterOS/RouterBOOT (Phase 0); target verified at 7.25.2; never downgrade |
| Device-mode locks RouterBOOT after upgrade | Cannot change boot settings | Re-check `/system device-mode print`; physical confirmation if needed |
| SFP wiring unknown | SFP unusable | ether1/SFP verified independent; `dtb_config`; qca807x SFP support; test copper and fiber |
| Missing Wi-Fi BDF entry | Wrong calibration/power | Add board to `11-ath10k-caldata`; verify generated BDF |
| 16 MB flash too small | Image does not fit | 25.12 hAP ac² image is ~8.2 MB; keep package budget, trim LuCI/extras |
| Modem firmware upgrade bricks EP06 | No LTE | Only if eSIM requires it; QFirehose, stable power, documented rollback |
| PII/secrets in git | Privacy leak | Never commit dumps/exports; `.gitignore`; review before push |
| Production downtime | Service outage | Maintenance window; backup; config rebuild plan |

## 11. Rollback

1. **Normal:** Netinstall RouterOS over Ethernet (reset-button boot), restore
   the `config.rsc` export, verify the license.
2. **OpenWrt boot failure:** netboot the initramfs, inspect, reflash the
   sysupgrade image, or Netinstall RouterOS.
3. **RouterBOOT damage:** power on with reset already pressed to load the
   backup RouterBOOT loader (per the manual), then Netinstall or repair the
   main loader.
4. **Flash damage (last resort only):** use an SPI clip and CH341A (or
   equivalent) only if Netinstall and the backup RouterBOOT loader cannot
   recover the unit; restore the full 16 MB dump, verify the RouterBOOT area
   byte-for-byte, and confirm RouterOS boots.

## 12. Open questions

- UART header location/pinout and physical console verification: skipped by
  decision 2026-12-25 (outdoor unit, no accessible header and pinmux conflict
  unresolved); UART node/pinctrl/stdout-path omitted from the board DTS.
- Reset button/failsafe behaviour. LED-to-label mapping is verified
  (POWER, SFP, ETH, SIGNAL1–5; sysfs toggles match).
- USB-A controller assignment (enumerates on the second xHCI usb3 bus as
  expected `usb2@6000000` path) — mass-storage mount/write test passed
  2026-12-24; reconcile DTS naming during upstream review.
- SFP 1000BASE-X fiber-module validation. Copper 1000BASE-T operation is
  RAM-validated at 1 Gbps/full
  with bidirectional traffic, forced 100 Mbit/s copper renegotiation, and
  down/up recovery using the active-low TX_DISABLE DTS fix plus one-case
  `qca807x` SGMII acceptance
  (`docs/sfp-routeros-behavior-spec.md`,
  `docs/sfp-cleanroom-implementation.md`); the earlier OpenWrt no-link was
  caused by active-high `tx-disable-gpios` holding the module transmitter
  disabled. OpenWrt SFP throughput is measured (single-stream 756.9/935.2
  Mbit/s push/pull; 4-stream ~919 Mbit/s each way; iperf3 via C7 CPU endpoint
  290/248 Mbit/s, C7-limited). Physical hotplug was RAM-validated on
  2026-12-24 (multiple remove/reinsert cycles, mod-def0/LOS and carrier
  transitions, EEPROM re-read, link/traffic/counter recovery). RouterOS live
  FDT/QCOM-branch details remain open; module 88E1111 is intentionally left
  unbound/default.
- LTE MBIM IPv4 data, APN/PIN handling, band/cell-lock policy, roaming
  policy and throughput are RAM-validated (2026-12-24); the home PDN is
  IPv4-only and only one B1 cell is campable locally, so IPv6/roaming
  attach/CA and EP06 `03A08` eSIM behaviour with a physical eUICC remain
  open (is `04A22+` mandatory?). The EP06 returns at `AT+CFUN=0` after
  boot/reset/power-cycle; local carry patch `openwrt-0004` provides the
  automatic `AT+CFUN=1` hotplug trigger for production, and the final
  `gcom` helper was RAM-validated on the 2026-12-25 production image
  (`docs/production-image-validation.md`).
- Wi-Fi AP association is RAM-validated on both bands with a phone client
  (802.11n 1×1); laptop/2×2 throughput, 11ac 80 MHz, DFS and WPA3 validation
  remain open.
- Flash install, 10 cold boots, sysupgrade/failsafe, Netinstall recovery,
  reset button. Physical UART console validation is skipped and UART is
  omitted from the board DTS.

## 13. References

- OpenWrt ipq40xx target: `target/linux/ipq40xx/`
  - `image/mikrotik.mk`
  - `dts/qcom-ipq4018-hap-ac2.dts`
  - `dts/qcom-ipq4019-hap-ac3-lte6-kit.dts`
  - `base-files/etc/hotplug.d/firmware/11-ath10k-caldata`
- OpenWrt wiki: "Common Procedures for MikroTik RouterBoard Products" —
  documents `-sysupgrade-v7.bin` for recent RouterBOOT v7 bootloaders
  (tested on `routerboard-mapl-2nd`) and the RouterBOOT 7.19.6 bootloop fix.
- MikroTik forum: "Fixes for booting non ROS kernels (eg. OpenWRT) in 7.19.6
  and 7.20".
- OpenWrt PR #4679 — dynamic MikroTik BDF loading (closed unmerged; the
  mechanism landed in-tree: `board-ahb-*.wifi.bin` naming plus the sysfs
  `wlan_data` extraction).
- OpenWrt forum: "Support for MikroTik hAP ac2", "Mikrotik RouterOS v7.x and
  OpenWrt sysupgrade", "IPQ-4019 based Mikrotiks ie Netmetal ac2?".
- MikroTik NetMetal ac² product page and user manual.
- MikroTik RouterOS LTE/5G manual (eSIM/LPA, EP06 support table).
- Linux `routerbootpart` parser and MikroTik `rb_nvmem` driver.
- Linux `qca807x` PHY driver / DT binding (QCA8072 combo port, SFP).
- QCA8072 datasheet (dual-port PHY, 1000BASE-X/100BASE-FX combo).
- MBReviews NetMetal ac² teardown (QCA8072, W25Q128, 256 MB RAM).
- GL.iNet EP06-E eSIM firmware note (`EP06ELAR04A22M4G`).
- Quectel EP06 series specification.

## 14. Decision log

| Date | Decision |
| --- | --- |
| 2026-12-09 | Read-only reconnaissance completed; port judged feasible. |
| 2026-12-09 | Strategy: dump `dtb_config` via netboot before any flash write. |
| 2026-12-10 | Repository created; plan drafted; GPL-2.0-only license. |
| 2026-12-10 | Plan review: RouterBOOT freeze (≥ 7.19.6), netinstall dry-run in Phase 0, SPI-clip read fallback, caldata 4 blocks, calibration-variant kept, ether1/SFP confirmed independent. |
| 2026-12-10 | Goal set: first-class upstreamable support for the general audience; plan adjusted (upstream-first strategy, no-new-kernel-patches rule, PR evidence checklist, single-commit convention, ToH deliverable). |
| 2026-12-21 | Phase 1 flash backup obtained over netboot: double-read full 16 MiB dump (identical SHA-256) + real `dtb_config`; flash confirmed GD25Q128. Post-boot read failure root cause: hAP ac3 LTE6 board.d drove GPIO45 low as an LTE antenna switch, but on NetMetal ac² GPIO45 is SPI CS1 for the `spi-ts@1` temperature sensor, causing SPI bus contention; holding GPIO45 high fixes reads. Real DTB also shows the temperature sensor node and unusual SPI pinmux to reconcile in the board DTS. |
| 2026-12-21 | Target base fixed to OpenWrt snapshot (`master`), not a stable release; clean-room implementation targets `tmp/openwrt-snapshot` (kernel 6.18). |
| 2026-12-21 | Offline hardware spec (`docs/hardware-spec.md`) and clean-room snapshot board-support patch produced; DTS compiles, checkpatch clean, not yet built or hardware-validated. |
| 2026-12-22 | Full OpenWrt snapshot build for `mikrotik_netmetal-ac2` succeeded (Linux 6.18.68); initramfs 8,015,148 bytes and sysupgrade/sysupgrade-v7 8,454,715 bytes fit the 15 MiB firmware partition; hardware boot still pending. |
| 2026-12-22 | Added flashing/recovery verification matrix; SPI clip explicitly last-resort only, not routine verification/rehearsal. |
| 2026-12-22 | RAM bring-up passed probing/control baseline on netbooted 6.18.68 initramfs: flash/MTD reads, GPIO hogs, Ethernet/PSGMII, Wi-Fi radios+BDFs, LTE modem enumeration/AT/MBIM, LEDs/keys, UART init. Fixed DTS `partition@80000` `#address-cells`/`#size-cells` warning and added GPIO49 output-low `lte-reset` hog (RouterBoot left GPIO49 high holding EP06 in reset). Rebuilt images; no kernel patches added. Copper SFP module rejected by in-tree `qca807x` (SGMII vs 1000BASEX/100BASEX); fiber 1000BASE-X module validation still required. Router returned to RouterOS; no flash writes yet. |
| 2026-12-23 | Captured RouterOS copper-SFP diagnostics in `docs/sfp-routeros-diagnostics.md`: OptTech OTSFP-TX links at 1 Gbps full duplex, EEPROM/control signals/counters clean, ~889/620 Mbit/s through the SFP cage. Confirms hardware/cage work; OpenWrt `qca807x` SGMII/1000BASE-T rejection is the remaining driver issue. |
| 2026-12-23 | Offline SFP research (`docs/sfp-openwrt-research.md`): QCA8072 PSGMII combo mode only supports 1000BASE-X/100BASE-FX (SGMII only in unusable QSGMII+SGMII option 3); module must fall back to 1000BASE-X at 1 Gbps. Built test-only RAM initramfs (not hardware-tested) with candidate `qca807x` fallback patch and `ethtool`; hardware RAM test pending. |
| 2026-12-24 | Hardware test: RouterOS linked the copper SFP at 100 Mbit/s when Archer WAN PHY was forced to 100BASE-TX and passed ARP; OpenWrt test image accepted the SGMII-selected module but `sfp1` stayed no-carrier. Module contains unbound Marvell 88E1111 (`0x01410cc2`); manual register matrices failed. QCA package mode 4 broke `ether1`; a runtime PSGMII control-PHY reset dropped management and required a power cycle. Netboot server stopped before recovery so NAND RouterOS boots next. |
| 2026-12-24 | Offline isolated RE of RouterOS 7.25.2 modules produced `docs/sfp-routeros-behavior-spec.md`: RouterOS never accesses the module 88E1111; it full-writes QCA8072 PHY4 reg `0x1f` to `0x0503`, never sets MMD7 `0x807e`, uses EEPROM-based copper/100FX classification, and has a conditional QCOM package/PSGMII calibration path whose live branch remains open. Fresh clean-room implementation session produced `patches/openwrt-0002-generic-add-QCA8072-copper-SFP-support.patch` and `docs/sfp-cleanroom-implementation.md`; checkpatch and ARM compile pass, hardware RAM test pending. |
| 2026-12-24 | Hardware RAM validation found OpenWrt's remaining blocker: cage TX_DISABLE on GPIO27 is physically active-low, so `GPIO_ACTIVE_HIGH` held the module TX disabled. DTS changed to `GPIO_ACTIVE_LOW` in the board patch; clean-room kernel patch trimmed to the minimal `case PHY_INTERFACE_MODE_SGMII:` in `qca807x_sfp_insert()`. Clean full rebuild validated: `sfp1` links 1 Gbps/full, bidirectional ping and counters clean, forced 100 Mbit/s copper traffic passes with host at 1 Gbps/full, `sfp1` down/up toggles GPIO27 and recovers; RouterOS restored; fiber loopback/hotplug still pending. |
| 2026-12-24 | Negative control (active-low DTS, unmodified upstream `qca807x`) rejects the OTSFP-TX (`Incompatible SFP module inserted`, SFP state error, `tx_disable:1`, `sfp1` no-carrier, PHY4 reg31=`0x8500`). Throughput bench on minimal image: `iperf3` via C7 CPU endpoint 290/248 Mbit/s (C7-limited); C7 switch hairpin + OpenWrt endpoint single-stream 756.9 Mbit/s push / 935.2 Mbit/s pull, 4-stream aggregate ~919 Mbit/s both directions, zero error counters (C7 port1 and OpenWrt SFP counters verified). Temporary second DSA bridge `br-sfp` caused unicast forwarding loss and required a power cycle; router restored to RouterOS, C7 config restored. |
| 2026-12-24 | Expanded RAM validation bench on private test overlay/initramfs (WPA2 APs on both radios, static management LAN with DHCP off, MBIM LTE profile from backup, `ethtool`/`iperf3`/`tcpdump`, USB-storage modules). Results: Ether1 iperf3 single-stream 669/940 Mbit/s (devVM→OpenWrt/reverse, 90 retrans ingress) and 4-stream 596/940 Mbit/s, zero errors; EP06 left at `AT+CFUN=0` after RouterOS boot, `AT+CFUN=1` enabled MBIM IPv4 data (default route, DNS, HTTP/HTTPS 204); Wi-Fi 5 GHz ~88–117 Mbit/s both ways and 2.4 GHz ~43–54/10 Mbit/s with a 802.11n 1×1 phone client (laptop retest pending); USB-A mass-storage mount/write passed; all 8 LEDs toggled and panel mapping confirmed (POWER, SFP, ETH, SIGNAL1–5); SFP copper physical hotplug recovered cleanly after multiple removals/reinsertions. Build note: stale unpatched kernel build dir from the negative control had to be forced to apply patch 713. No flash writes; RouterOS and C7 restored. |
| 2026-12-24 | LTE/miniPCIe/thermal RAM validation on private test DTB (no flash writes, C7 VRRP backup held LAN): EP06-E MBIM IPv4 works with `internet.yota`; APN/PIN handling, roaming policy, band masks and cell locks tested (network accepts wrong APN, `mbim.sh` requires non-empty APN, home PDN is IPv4-only, only B1 EARFCN 200 PCI 58 campable); throughput 7–21 Mbit/s DL / 3–5 Mbit/s UL on the weak B1 cell, similar to RouterOS; GPIO51 power-cycle and GPIO49 reset drop/re-enumerate USB in ~7 s, modem returns at `AT+CFUN=0` and needs automatic `AT+CFUN=1`; 1 h 4-core load + LTE ping/HTTP stable (load ~4.1, ath10k temps max 35/32 °C, no throttle/oops, 3622/3622 pings, 12/12 HTTP 204). Details in `docs/lte-ram-validation.md`; RouterOS restored, C7 back to BACKUP. |
| 2026-12-25 | Decision: skip physical UART console validation (outdoor unit, no accessible header; vendor `dtb_config` pinmux conflicts with inherited hAP ac³ settings) and omit the unverified UART pinctrl/node/stdout-path from the board DTS. |
| 2026-12-25 | Added local production carry `patches/openwrt-0004-ipq40xx-add-local-EP06-CFUN-trigger.patch`: adds `comgt` to the NetMetal ac2 image and installs a board/USB-ID-guarded `/etc/hotplug.d/usbmisc/10-ep06-cfun` script sending `AT+CFUN=1` on the EP06-E AT interface when `cdc-wdm` appears. Kept out of the upstream board patch. |
| 2026-12-25 | Rebased the final production patch set onto OpenWrt master `b2814cd0330c6abfaced142e64fa17e1687535de` (Linux 6.18.68): moved the QCA807x SGMII acceptance carry to generic pending `716-...` (`patches/openwrt-0002-generic-...`), kept the generic `980-` rb-spi-ts carry, omitted UART, and included the local `comgt`/`gcom` EP06 helper. Clean production build (no test overlay/packages): initramfs 8,044,724 B (`61e17128...be0703c`), sysupgrade/v7 8,520,252 B (`a25fb2ff...eed6a50` / `a6f8577b...9eb0e3ed`), manifest 138 packages incl. `comgt`/`chat`, ~7.2 MB headroom under the 15 MiB partition limit. |
| 2026-12-25 | Production RAM verification on the rebased image via netboot (private config-only overlay; no flash writes): procd watchdog path `ubus call system watchdog` running/30 s/5 s (no custom petter), `sfp1` 1 Gbps/full with clean counters, `rb_spi_ts` `in0` VAUX 50504 mV / board 14555 m°C with unchanged MTD hashes, both APs up, LTE MBIM IPv4 up with DNS/ping/HTTP(S) 204, and cold-modem recovery (`AT+CFUN=0` + USB re-enumerate -> production helper logged `AT+CFUN=1 applied`, MBIM WAN auto-recovered in ~20 s). RouterOS restored with `boot-device=nand-if-fail-then-ethernet` and `lte1` `AT+CFUN=1`; details in `docs/production-image-validation.md`. |

## 15. Copper-SFP kernel upstreaming and local-carry plan

Goal: upstream the board support independently of the copper SFP module, submit
the generic `qca807x` behavior change to Linux, and keep a minimal local patch
for own images until the change reaches OpenWrt's kernel.

### 15.1 Decisions and boundaries

- The board-specific fix `tx-disable-gpios = <&tlmm 27 GPIO_ACTIVE_LOW>` stays
  in the board-support patch; it is verified hardware wiring, not a driver
  quirk.
- The `PHY_INTERFACE_MODE_SGMII` acceptance in `qca807x` is a generic Linux PHY
  driver change, modeled on `at8031_sfp_insert()` in the same directory:
  accept SGMII-selected modules with a warning (they only work if they fall
  back to 1000BASE-X) and configure the PSGMII combo/fiber path.
- The copper module is not a blocker for board acceptance; ether1, Wi-Fi, LTE
  and the in-tree 1000BASE-X SFP path are independent. Board PR and Linux
  driver patch are submitted in parallel.
- Local use needs only a small kernel patch in a custom OpenWrt build; it does
  **not** need a standalone kmod package (see 15.4).

### 15.2 Workstream A — Linux kernel (netdev/net-next)

- [ ] Rebase the minimal quirk against current `net-next`, not just the
      OpenWrt 6.18 snapshot. Linux master has converted `qca807x` to the
      `phy_port` API; `qca807x_sfp_insert()` is replaced by
      `qca807x_attach_mii_port()` / `qca807x_configure_serdes()`. Add SGMII
      acceptance/interface support in the combo MII port path with the same
      PSGMII combo/fiber setup and an `at8031_sfp_insert()`-style warning.
- [ ] Keep the change generic and minimal: no NetMetal-specific checks, no
      DT binding changes, no module-name list; explain the QCA807x combo
      SerDes constraint (1000BASE-X/100BASE-FX only) and the 1000BASE-T SFP
      fallback behavior in the commit message.
- [ ] Validate the rebased patch with the OptTech OTSFP-TX: 1 Gbps/full link,
      bidirectional traffic, zero error counters, forced 100 Mbit/s copper,
      and throughput counters; repeat the negative control without the patch.
      Test a 1000BASE-X fiber module if available before submission.
- [ ] Run `scripts/get_maintainer.pl
      drivers/net/phy/qcom/qca807x.c`, prepare a `[PATCH net-next]` patch/cover
      letter with hardware evidence, send to netdev, CC the PHY driver
      maintainers/authors and relevant lists, and address review comments.
- [ ] Record the upstream commit hash after merge. Prepare the OpenWrt
      backport/pending patch from that commit (or keep a `Link:` to the
      submitted patch until then).

### 15.3 Workstream B — OpenWrt board support

- [ ] Finish the board validation items that are actual acceptance blockers:
      flash boot + 10 cold boots, sysupgrade/failsafe, Netinstall recovery,
      fiber 1000BASE-X loopback, reset button, laptop Wi-Fi retest
      (2×2/11ac/DFS/WPA3) and eSIM as applicable (RAM bench already
      covered Ether1, copper SFP + hotplug, both-band WPA2 AP association,
      MBIM IPv4/APN/band/policy/throughput, miniPCIe power-cycle and 1 h
      thermal/load, USB-A and LED mapping; IPv6/roaming attach unavailable
      locally).
- [ ] Submit the board-support PR with DTS (including active-low
      `tx-disable-gpios`), image entry, board.d and caldata hotplug. Keep it
      free of copper-SFP kernel hacks; describe the copper-module limitation
      and reference the upstream Linux patch.
- [ ] If copper SFP support is desired in OpenWrt images before the upstream
      kernel change lands, add a separate generic kernel commit/PR under
      `target/linux/generic/pending-6.18/` (or `backport-6.18/` once merged)
      with `Link:`/`Signed-off-by` provenance. Do not leave it as an
      `ipq40xx`-specific patch in the board PR. Drop/replace it when the
      kernel bump includes the upstream commit.
- [ ] Document the SFP status honestly in the PR and wiki: in-tree 1000BASE-X
      fiber path; 1000BASE-T copper module verified with the minimal
      `qca807x` patch; no board-specific SGMII hack.

### 15.4 Workstream C — Local builds while upstream catches up

- [x] Keep `patches/openwrt-0002-generic-add-QCA8072-copper-SFP-support.patch`
      in this repo (the inner kernel patch is the single minimal `qca807x`
      change, finalized as generic pending `716-...`) and build local images
      with it (rebuilt/RAM-validated 2026-12-25 on `b2814cd0330c`); no flash
      install until the Phase 5 criteria are met.
- [ ] Do not turn it into a standalone OpenWrt kmod package for stock images:
      `qca807x` is built-in (`CONFIG_QCA807X_PHY=y` in
      `target/linux/ipq40xx/config-6.18`) and there is no
      `kmod-phy-qca807x` package, so a userspace/kmod package cannot replace
      it. If a packaged module is ever required for a custom build, it needs a
      custom target config with `CONFIG_QCA807X_PHY=m` plus a
      `KernelPackage/phy-qca807x` definition (patterned after
      `phy-at803x`), autoload/probe testing, and exact kernel ABI matching; this
      is optional and not recommended for the one-line quirk.
- [ ] Once the Linux patch is merged and an OpenWrt snapshot/stable bump
      contains it, remove the local patch and rebuild/revalidate.

### 15.5 Acceptance criteria

- Linux `qca807x` patch is submitted to netdev, reviewed, and merged (or
  clearly tracked as under review with a `Link:`).
- OpenWrt board-support PR does not depend on the copper SFP quirk and can
  merge with the active-low DTS fix and documented SFP limitation.
- If carried in OpenWrt, the `qca807x` change is a generic pending/backport
  patch with upstream provenance, not an ipq40xx-only patch.
- Local images remain buildable with the minimal patch until the upstream
  change lands; no flash write is performed before Phase 5/8 gates.

### 15.6 Risks and mitigations

| Risk | Mitigation |
| --- | --- |
| Linux master API churn (`phy_port` vs `sfp_insert`) | Rebase on current `net-next`; validate on a fresh tree; keep the 6.18 patch only for local OpenWrt builds. |
| Reviewer wants narrower acceptance or a module quirk | Point to `at8031_sfp_insert()` precedent, keep the warning clear, explain tested module fallback and SGMII-only failure mode; test a second module if available. |
| Fiber path not validated yet | Complete 1000BASE-X optical-loopback test before board PR; copper quirk is independent of fiber path. |
| OpenWrt reviewers require no pending kernel patch | Submit board PR first without the quirk; land kernel patch upstream and backport it separately; state the limitation in PR/wiki. |
| Local packaged-kmod request | Keep custom image patch workflow; only create a custom `=m` KernelPackage if a real distribution requirement appears (not needed for stock/upstream). |

## 16. rb-spi-ts sensor driver plan

Goal: expose the board SPI temperature/voltage sensor (currently kept
deselected by the GPIO45 `spi-ts-cs` hog) as a clean-room, upstreamable hwmon
driver without mixing it into the board-support PR.

Current facts:

- Real `dtb_config` has `spi-ts@1` on `spi@78b5000`: compatible `rb-spi-ts`,
  `reg = <1>`, `spi-max-frequency = <1000000>`, CS1 on GPIO45
  (`qcom,gpio-cs1 = <&tlmm 45 1>`); RouterOS `/system health` reports ~49.6 V
  / ~14-17 °C.
- RouterOS carries `ts.ko` with `rb-spi-ts`/`rb2011-spi-ts` hwmon attributes
  (`temp1_input`, `in1_input`, `in2_input`) plus touchscreen/LCD/misc code;
  the 5.6.3 GPL disclosure has DTS references but not the `ts` driver source.
- Mainline `ads7846` already has hwmon temperature/voltage support (ADS7846/
  TSC2046/ZT2046Q-class devices), but expects a touchscreen IRQ and regulator;
  check whether the NetMetal sensor is protocol-compatible before writing a
  new driver.

Decisions and boundaries:

- **Separate kernel patch, not part of the board-support patch and not a
  custom kmod package.** Driver/binding live in a separate Linux hwmon/DT
  series; local OpenWrt carrying is a separate patch with an inner generic
  kernel patch.
- Clean-room only: produce a sanitized behavioral spec first; do not copy
  vendor `ts.ko` code. Implement hwmon only; do not port RouterOS touchscreen,
  LCD or misc `/dev/ts` behaviour.
- Keep the GPIO45 hog and omit `spi-ts@1` from the board DTS until the driver
  and CS1 handling are carried and RAM-tested; then add the node, add GPIO45
  as CS1 and remove the hog in a focused change.

### 16.1 Workstream A — clean-room protocol specification

- [x] Determine whether the sensor is ADS7846/TSC2046-compatible (datasheet
      and non-destructive SPI capture/black-box probing); document SPI mode,
      framing, command bytes, sample width, channel mapping and voltage/
      temperature scaling.
- [x] Produce `docs/rb-spi-ts-behavior-spec.md` (sanitized, confidence
      labels, CS1 polarity/timing and shared-bus constraints) without copying
      vendor code or device-unique data.
- [x] Decide reuse path: extend/quirk in-tree `ads7846` for hwmon-only use,
      or add a dedicated minimal hwmon driver.

### 16.2 Workstream B — Linux kernel upstreaming

- [x] Implement a minimal hwmon driver (temperature + two voltage channels)
      with DT binding using `mikrotik,rb-spi-ts` and legacy match strings
      `rb-spi-ts`/`rb2011-spi-ts`; verify `checkpatch.pl`, `dtbs_check` and a
      clean build.
- [x] RAM-validate with the board DTS node + CS1 entry: readings match
      RouterOS health (~49-50 V, ~14-17 °C at ambient), no SPI errors, and
      flash MTD reads/hashes remain intact (shared SPI bus); repeat without
      the driver/CS node as negative control.
- [ ] Submit the driver + binding series to the hwmon/SPI/DT maintainers
      (`[PATCH]`/cover letter with hardware evidence); address review comments
      and record the upstream `Link:`/commit.

### 16.3 Workstream C — OpenWrt carry and board integration

- [x] Add a separate `patches/openwrt-0003-...` carry patch containing the
      driver/binding (or `ads7846` hwmon-only quirk) under
      `target/linux/generic/pending-6.18/` (or `backport-6.18/` once merged),
      with `CONFIG_SENSORS_RB_SPI_TS=y` in `target/linux/ipq40xx/config-6.18`
      (or the appropriate in-tree `ads7846` config); do not add a custom
      `kmod-*` package.
- [x] Update the board DTS only with the driver carried: add `spi-ts@1`
      (`reg = <1>`, 1 MHz), add GPIO45 as CS1 in the SPI controller's CS
      mapping and remove the GPIO45 hog; keep all other board DTS changes in
      `patches/openwrt-0001-...`.
- [x] Validate on netbooted RAM: hwmon readings, flash read/write-safety
      checks, reboot/netboot recovery, no probe errors; keep no flash writes
      until Phase 5/8 gates.
- [ ] If the sensor is optional and the driver is not yet accepted, submit
      the board PR with the GPIO45 hog/no sensor node and add the DTS change
      later with the upstream driver; document sensor status in PR/wiki.

### 16.4 Acceptance criteria and risks

Acceptance: sanitized behavioral spec exists; hwmon temperature and voltage
readings work on the target without disturbing SPI flash; the Linux
driver/binding is submitted upstream (or clearly tracked with `Link:`); the
OpenWrt carry is a separate patch and the board-support PR remains
independently reviewable; no custom kmod package is required.

Status 2026-12-24: behavior spec, upstream driver/binding series
(`patches/linux-0001-*`, `patches/linux-0002-*`), OpenWrt carry
(`patches/openwrt-0003-*`), clean build, positive/negative RAM validation and
RouterOS restore are complete (`docs/rb-spi-ts-cleanroom-implementation.md`).
The Linux series is prepared; sending it to the maintainers and recording an
upstream `Link:` remain pending. Board PR submission remains pending as
before.

| Risk | Mitigation |
| --- | --- |
| Protocol is proprietary/undocumented | Decide by clean-room capture; if ADS7846-compatible reuse/extend `ads7846`, otherwise keep a small dedicated driver; sensor is optional and must not block board PR. |
| GPIO45/CS1 contention corrupts SPI flash | Keep hog until driver handles CS1; verify CS polarity and flash read/hash safety on RAM boot before enabling. |
| Mainline `ads7846` requires IRQ/regulator/touchscreen | Add a minimal hwmon-only quirk or use a small dedicated hwmon driver; keep binding vendor-prefixed. |
| Upstream rejects board-specific/custom-protocol driver | Provide sanitized protocol evidence and hardware test results; keep the driver independent and optional; document limitation if not accepted. |
| Temptation to ship a local kmod package | Prefer built-in config + generic pending/backport patch; a custom `KernelPackage` is not suitable for the upstream board PR. |
