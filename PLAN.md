# Port plan: OpenWrt on MikroTik NetMetal ac²

Draft 1 — 2026-12-10. Based on read-only reconnaissance of the target on
2026-12-09 (RouterOS 7.25.2, RouterBOOT 7.25.2).

## 1. Objective and definition of done

Goal: a maintainable OpenWrt port for `RBD23UGS-5HPacD2HnD` that boots from
flash under the factory RouterBOOT 7.25.2 and keeps RouterOS recoverable.

Done when:

- [ ] `openwrt-...-mikrotik_netmetal-ac2-squashfs-sysupgrade-v7.bin` boots
      from flash, 10/10 cold boots.
- [ ] ether1 (1 GbE), SFP (copper, and fiber if a module is available) and
      both Wi-Fi radios (2.4 GHz n, 5 GHz ac) work with per-device BDFs.
- [ ] EP06-E LTE data works (MBIM or QMI); eSIM works with a physical eUICC.
- [ ] LEDs, reset button, USB-A and miniPCIe power work.
- [ ] No kernel oops/panics; the image fits the 16 MB flash with headroom.
- [ ] Netinstall recovery to RouterOS is tested and documented.
- [ ] A full 16 MB flash dump is stored offline and verified by checksum.

Non-goals: 802.11ax, 160 MHz, MU-MIMO/beamforming extras, MikroTik Nv2/CapsMan,
RouterOS/OpenWrt dual-boot, migrating the RouterOS license.

## 2. Verified hardware baseline

| Item | Value |
| --- | --- |
| Board | `RBD23UGS-5HPacD2HnD` (NetMetal ac², product `...-NM`) |
| SoC | Qualcomm IPQ-4019, 4× Cortex-A7, 716 MHz nominal |
| RAM | 256 MB |
| Flash | 16 MB SPI NOR (Winbond W25Q128 per teardown) |
| Wi-Fi 2.4 GHz | IPQ4019, 802.11b/g/n, 2×2:2, 300 Mbit/s |
| Wi-Fi 5 GHz | IPQ4019, 802.11a/n/ac, 2×2:2, 80 MHz, 867 Mbit/s |
| Ethernet | QCA8072: 1× GbE + 1× SFP (1000BASE-X/100BASE-FX combo) |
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

## 5. Strategy

1. Do not write flash until the full 16 MB dump exists.
2. Use a stock hAP ac² or hAP ac³ initramfs to probe the flash wiring; no
   custom build is required for the first look.
3. Derive the DTS from `dtb_config`; use hAP ac² (SoC, SPI, partitions) and
   hAP ac³ LTE6 (USB, mPCIe) as templates.
4. Bring up in RAM first, then flash.
5. Keep every step reversible; log the exact commands and results.

## 6. Phases

### Phase 0 — Preparation and safety

- [ ] Record baseline: `/system resource print`, `/system routerboard print`,
      `/system device-mode print`, `/interface print`, `/export show-sensitive`.
- [ ] Run the read-only backup tool from the `mikrotik_tools` repo:
      `poetry run python mikrotik_backup.py 172.16.0.254`.
- [ ] Store backups offline: config export, license info, netinstall notes.
- [ ] Plan the config rebuild: LTE WAN/APN, bridges, WireGuard, SSIDs, firewall.
- [ ] Schedule the maintenance window; confirm PoE/DC power and physical access.
- [ ] Prepare a laptop with `dnsmasq` (BOOTP/TFTP) and Ethernet; a 3.3 V
      USB-UART is strongly recommended.
- [ ] Have a recovery kit ready: SOIC-8/16 clip + CH341A (or equivalent) and
      the full-flash restore procedure.
- [ ] Do not start Phase 1 without a tested recovery plan.

Acceptance: backups verified; window approved; recovery kit available.

### Phase 1 — Read-only reconnaissance

Goal: obtain `dtb_config` and a full 16 MB flash dump without writing the
firmware partition. The only write is the one-time RouterBOOT boot override.

- [ ] (Recommended) Open the case, locate the UART header and capture the
      RouterBOOT boot log at 115200 8N1.
- [ ] Start `dnsmasq` BOOTP/TFTP on the laptop, connected to ether1. Example:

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
- [ ] If flash probes, dump over SSH (adjust mtd indexes):

      cat /proc/mtd
      dd if=/dev/mtdX of=/tmp/dtb_config.bin
      dd if=/dev/mtd0 of=/tmp/full-flash.bin
      sha256sum /tmp/dtb_config.bin /tmp/full-flash.bin
      scp root@192.168.1.1:/tmp/dtb_config.bin .
      scp root@192.168.1.1:/tmp/full-flash.bin .

- [ ] Decompile on the laptop:
      `dtc -I dtb -O dts dtb_config.bin > dtb_config.dts`.
- [ ] Extract: SPI CS/pins, UART pins, QCA8072 PHY addresses/ports, SFP I²C
      bus/pins, USB/mPCIe power GPIOs, LED/button GPIOs.
- [ ] If neither initramfs probes flash: trace the flash wiring, build a
      minimal probe DTS, or use an SPI clip as the last resort.
- [ ] Restore RouterBOOT settings and boot RouterOS:

      /system routerboard settings set boot-device=nand-if-fail-then-ethernet

Acceptance: `dtb_config.dts` exists; the full flash dump is 16 MiB and
checksummed; the device is back on RouterOS. Do not commit raw dumps.

### Phase 2 — DTS v1

Create `target/linux/ipq40xx/dts/qcom-ipq4019-netmetal-ac2.dts`, compatible
`mikrotik,netmetal-ac2`.

- [ ] `#include "qcom-ipq4019.dtsi"`, 256 MB memory, `chosen/stdout-path`.
- [ ] TCSR nodes: Wi-Fi GLB, USB HS PHY host mode, ESS PSGMII, Wi-Fi NOC.
- [ ] SPI NOR: `blsp1_spi1`, pinctrl + CS from the DTB, `jedec,spi-nor`,
      16 MB partitions:
      `Qualcomm` 0x0–0x80000; `RouterBoot` 0x80000–0x100000 with
      `hard_config` (0x2000 + nvmem layout), `dtb_config`, `soft_config`;
      `firmware` 0x100000–0x1000000 with `mikrotik,minor`.
- [ ] MACs from `macaddr_hard` nvmem.
- [ ] USB2/USB3 PHYs and controllers; USB power GPIO hog; miniPCIe power hog.
- [ ] Switch: `qca,ipq4019-qca8337n`, PSGMII ethphy, QCA8072 PHY package
      (`qcom,qca8072-package`, `qcom,package-mode = "psgmii"`), port mapping;
      ether1 label; SFP node (`sff,sfp`) + I²C; combo-port mode.
- [ ] Wi-Fi `wifi0`/`wifi1` enabled; no static calibration variant (the
      hotplug provides the per-device BDF).
- [ ] 8 LEDs (power, SFP, ETH, 5 signal), reset button, default states.
- [ ] UART pinctrl for the console.
- [ ] `label-mac-device` and aliases.

Acceptance: `make dtbs` clean; no dtc warnings; nodes match `dtb_config`;
initramfs boots with all peripherals probed.

### Phase 3 — Image integration

- [ ] Add `Device/mikrotik_netmetal-ac2` to
      `target/linux/ipq40xx/image/mikrotik.mk` using `Device/mikrotik_nor`
      and `SOC := qcom-ipq4019`. Sketch:

      define Device/mikrotik_netmetal-ac2
          $(call Device/mikrotik_nor)
          DEVICE_MODEL := NetMetal ac2
          SOC := qcom-ipq4019
          DEVICE_PACKAGES := -kmod-ath10k-ct kmod-ath10k-ct-smallbuffers \
              kmod-usb-net-cdc-mbim umbim kmod-usb-serial-option \
              kmod-usb-acm kmod-usb-net-qmi-wwan uqmi
      endef
      TARGET_DEVICES += mikrotik_netmetal-ac2

- [ ] Add `mikrotik,netmetal-ac2` to both cases in
      `target/linux/ipq40xx/base-files/etc/hotplug.d/firmware/11-ath10k-caldata`.
- [ ] Add board defaults in `target/linux/ipq40xx/base-files/etc/board.d/`
      (`01_leds`, `02_network`; decide LAN/WAN mapping for ether1/SFP).
- [ ] Build target `ipq40xx/mikrotik`, device `mikrotik_netmetal-ac2`.
- [ ] Confirm both `...-initramfs-kernel.bin` and
      `...-squashfs-sysupgrade-v7.bin`; check size against the 15 MiB
      firmware partition.
- [ ] `make checkpatch` / style checks.

Acceptance: images build reproducibly; the `-v7` image fits with headroom;
metadata is correct.

### Phase 4 — RAM bring-up

- [ ] Netboot the new initramfs.
- [ ] Check `/proc/mtd`, dmesg for oops/warnings, PHY probe, SFP insert/remove,
      USB enumeration (`lsusb`), Wi-Fi radios, BDF files and MAC addresses.
- [ ] Test ether1 and the SFP copper module; run `iperf3`.
- [ ] Test the LTE modem (AT, MBIM/QMI).
- [ ] Iterate the DTS until all blocks probe cleanly.

Acceptance: all blocks present; no panics; Ethernet, Wi-Fi and modem work in
RAM.

### Phase 5 — Flash and validate

- [ ] Re-verify the full flash dump and SHA-256.
- [ ] `sysupgrade -n /tmp/...-squashfs-sysupgrade-v7.bin`.
- [ ] If the flash is ignored:
      `echo 1 > /sys/firmware/mikrotik/soft_config/commit`.
- [ ] Reboot; verify the image boots from flash.
- [ ] Run the test matrix (section 9); 10 cold boots.
- [ ] Test Netinstall recovery; document it.

Acceptance: stable flash boot; test matrix pass; recovery proven.

### Phase 6 — LTE and eSIM

- [ ] Determine the modem mode. It is currently MBIM
      (`AT+QCFG="usbnet",2`), stored in modem NVRAM. Either include MBIM
      support or switch to QMI (`AT+QCFG="usbnet",0`, then reboot).
- [ ] Configure the APN, IPv4/IPv6, roaming and band policy; test throughput.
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

- [ ] Split into clean patches: DTS, image entry, calibration hotplug, board.d.
- [ ] Commit messages, `Signed-off-by`, `checkpatch`.
- [ ] Open a PR to `openwrt/openwrt` with test logs and hardware details.
- [ ] Optionally add a Table of Hardware entry.

Acceptance: PR green; review comments addressed.

### Phase 8 — Recovery and rollback

- [ ] Netinstall RouterOS: reset-button boot, netinstall, restore config,
      verify the license.
- [ ] Full-flash restore via SPI clip (procedure documented).
- [ ] If OpenWrt fails to boot: netboot initramfs, reflash, or Netinstall.

Acceptance: documented, rehearsed; recovery time acceptable.

## 7. Wi-Fi plan

- Hardware: 5 GHz 802.11a/n/ac 2×2:2, 20/40/80 MHz, 867 Mbit/s PHY; 2.4 GHz
  802.11b/g/n 2×2:2, 300 Mbit/s. No 802.11ax, 160 MHz or 6 GHz.
- OpenWrt: ath10k / ath10k-ct (QCA4019) supports 802.11ac and DFS. Mainline
  ath10k does not expose the Wave-2 MU-MIMO/beamforming extras; expect
  hAP ac²-class performance.
- Calibration: the target's `11-ath10k-caldata` extracts the per-device BDFs
  from `hard_config/wlan_data` (2.4 GHz at 0x2f20, 5 GHz at 0xaf20 in the
  hard-config TLV). Add `mikrotik,netmetal-ac2` to both the pre-cal and
  board-2 cases.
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
| SFP | Copper RJ45 module, fiber module if available, DDMI | Link + traffic, no I²C errors |
| Wi-Fi 2.4 | 20/40 MHz, WPA2/WPA3, clients | Association + stable throughput |
| Wi-Fi 5 | 20/40/80 MHz, DFS, WPA2/WPA3 | Association + stable throughput |
| LTE | MBIM/QMI, APN, IPv4/IPv6, CA | Stable data, expected throughput |
| eSIM | Provision/activate/delete/reboot | Profile persists, data works |
| LEDs | All 8 LEDs | Correct functions |
| Reset | Button | Reboot/failsafe as configured |
| USB-A | Storage device | Enumerates and mounts |
| miniPCIe | Modem power cycle | Modem returns after reboot |
| Thermal | 1 h load | No throttling/oops |

## 10. Risks and mitigations

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Wrong flash layout/partition write | Bricked RouterBOOT | Full flash dump first; `dtb_config`; RAM bring-up before flash; SPI clip recovery |
| RouterBOOT v7 flash/netboot incompatibility | No boot | Use `-sysupgrade-v7.bin`; serial console; soft_config commit; Netinstall |
| Device-mode locks RouterBOOT after upgrade | Cannot change boot settings | Re-check `/system device-mode print`; physical confirmation if needed |
| SFP combo wiring unknown | SFP unusable | `dtb_config`; qca807x SFP support; test copper and fiber |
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
3. **Bootloader damage:** restore the full 16 MB dump with an SPI clip and
   CH341A (or equivalent); verify the RouterBOOT area byte-for-byte.

## 12. Open questions

- Exact SPI NOR CS and pinmux (from `dtb_config`).
- QCA8072 PHY addresses and switch-port mapping.
- SFP I²C bus/pins and LOS/mod-def0/tx-disable GPIOs.
- USB-A and miniPCIe power GPIOs.
- UART header location and pinout.
- Do the stock hAP ac²/ac³ initramfs images probe this board's flash?
- RouterBOOT v7 TFTP filename (`vmlinux`) and any size limit.
- EP06 `03A08` eSIM behaviour with a physical eUICC; is `04A22+` mandatory?
- SFP fiber-module compatibility (1000BASE-X/100BASE-FX).

## 13. References

- OpenWrt ipq40xx target: `target/linux/ipq40xx/`
  - `image/mikrotik.mk`
  - `dts/qcom-ipq4018-hap-ac2.dts`
  - `dts/qcom-ipq4019-hap-ac3-lte6-kit.dts`
  - `base-files/etc/hotplug.d/firmware/11-ath10k-caldata`
- OpenWrt commit `99cfba0` — RouterBOOT v7 NOR sysupgrade.
- OpenWrt commit `4d4462c` / PR #4679 — dynamic MikroTik BDF loading.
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
