# Production image rebase, build and RAM validation (2026-12-25)

Base: `openwrt/openwrt` master commit
`b2814cd0330c6abfaced142e64fa17e1687535de` (2026-12-25 09:15 +0100,
`r1-b2814cd033`), Linux 6.18.68. No flash writes were performed; RouterOS
was restored after the RAM test.

## Final production patch set

Applied in order to a clean tree at the base commit:

1. `patches/openwrt-0001-ipq40xx-add-support-for-MikroTik-NetMetal-ac2.patch`
   — board support: DTS (no UART/stdout-path; watchdog enabled; active-low
   SFP `tx-disable-gpios`; GPIO49 LTE-reset hog; GPIO51 mPCIe-power hog),
   image entry, board.d defaults, caldata hotplug, upgrade platform hook.
2. `patches/openwrt-0002-generic-add-QCA8072-copper-SFP-support.patch` —
   adds `target/linux/generic/pending-6.18/716-net-phy-qca807x-support-copper-SFP-modules.patch`
   (the minimal `qca807x_sfp_insert()` SGMII acceptance carry, moved from the
   old `ipq40xx/patches-6.18/713-...` location to the generic pending tree;
   local 6.18 production carry only).
3. `patches/openwrt-0003-ipq40xx-add-rb-spi-ts-hwmon-support.patch` —
   adds `target/linux/generic/pending-6.18/980-hwmon-rb-spi-ts.patch`,
   enables `CONFIG_SENSORS_RB_SPI_TS=y`, and wires `sensor@1` on SPI CS1
   (GPIO45) while removing the GPIO45 deselect hog.
4. `patches/openwrt-0004-ipq40xx-add-local-EP06-CFUN-trigger.patch` — adds
   `comgt` (with `chat`) to `Device/mikrotik_netmetal-ac2` and installs the
   executable `/etc/hotplug.d/usbmisc/10-ep06-cfun` helper that matches only
   the NetMetal ac2 board and Quectel EP06-E (`2c7c:0306`), finds the EP06 AT
   interface (`bInterfaceNumber=02`, `ttyUSB2`), and sends `AT+CFUN=1` via
   `gcom`/`/etc/gcom/runcommand.gcom`.

The outer patches and the inner kernel patches apply cleanly with `git apply`
to the base commit; both inner kernel patches apply to pristine Linux 6.18.68
sources. `scripts/checkpatch.pl --strict --no-tree --no-signoff` reports the
inner `716-...` patch clean and the raw `980-...` kernel diff with 0 errors
(only its expected missing-commit-description warning); outer patches
embedding patch files or executable hotplug scripts trigger only the known
`checkpatch` embedded-diff context/path/mode false positives.

## Production build

A clean `.config` was generated from only the target/subtarget/device
selection (`CONFIG_TARGET_ipq40xx=y`,
`CONFIG_TARGET_ipq40xx_mikrotik=y`,
`CONFIG_TARGET_ipq40xx_mikrotik_DEVICE_mikrotik_netmetal-ac2=y`), the kernel
build directory was cleaned (`make target/linux/clean`), and the images were
built with the final patch set and **no** test overlay or extra packages.

| Artifact | Size (bytes) | SHA-256 |
| --- | ---: | --- |
| `openwrt-ipq40xx-mikrotik-mikrotik_netmetal-ac2-initramfs-kernel.bin` | 8,044,724 | `61e17128463db79c25a6d81b62d13d89aea17d4c798e2aac96f4ad708be0703c` |
| `openwrt-ipq40xx-mikrotik-mikrotik_netmetal-ac2-squashfs-sysupgrade.bin` | 8,520,252 | `a25fb2ff64a679d0e1719825ad680d25f7abd56f334d5c9256e939791eed6a50` |
| `openwrt-ipq40xx-mikrotik-mikrotik_netmetal-ac2-squashfs-sysupgrade-v7.bin` | 8,520,252 | `a6f8577b22f63979cbf09a8527a7248106ef2a8b3d0eff706aff05ac9eb0e3ed` |

Bundle metadata: `version.buildinfo` `r1-b2814cd033`;
`config.buildinfo` contains only the three target-selection lines (no
test-bench packages); manifest has 138 packages including `comgt - 0.32-r38`,
`chat - 2.5.5-r2`, `kmod-usb-net-cdc-mbim`, `kmod-usb-serial-option`,
`kmod-sfp`, `kmod-i2c-gpio`, `umbim` and `uqmi`; no `tcpdump`,
`kmod-usb-storage`, `kmod-fs-*` or other test-only packages. The sysupgrade
image fits the 15 MiB (`0xf00000`) firmware partition with ~7.2 MB headroom.

The built rootfs (verified from the production sysupgrade squashfs) contains
the executable `10-ep06-cfun` (1604 bytes), `/usr/bin/comgt`, the
`/usr/bin/gcom` symlink and `/etc/gcom/runcommand.gcom`, and contains no test
overlay files (`99-netmetal-final-test` or SSH keys). The built DTB has
`stdout-path` absent, both `serial@*` nodes disabled, `watchdog@b017000`
`status = "okay"` (inherited `timeout-sec = <10>`), and `sensor@1`
(`mikrotik,rb-spi-ts`, 1 MHz, `mikrotik,vaux-lsb-microvolt = <13750>`).

## RAM verification image

For the netbooted RAM test the same four production patches were rebuilt
with only a private, config-only overlay (`files/`: SSH authorized key,
static management LAN with DHCP/RA/DHCPv6 disabled, WPA2 APs, MBIM WAN with
APN `internet.yota`/IPv4). The overlay did **not** include any CFUN helper,
custom watchdog petter, deadman reboot, or initramfs harness, so the
production `10-ep06-cfun` hotplug path and procd watchdog path were exercised
unchanged. Test initramfs: 8,042,780 bytes, SHA-256
`03a6c64cd073c3d3f8b9e897f57db926e7529fa3104905e727563cfc71f6e734`.

Boot was via RouterBOOT one-shot netboot (`try-ethernet-once-then-nand`),
TFTP transfer completed at 14 s and OpenWrt SSH came up at 14 s. Kernel:
`6.18.68 #0 SMP Fri Dec 25 08:15:54 2026`, board
`mikrotik,netmetal-ac2`. No oops/panic occurred; the only warning in dmesg
was the expected `unable to open an initial console` because UART is
intentionally omitted from the board DTS.

### Board checks

- **Watchdog (production procd path):** `ubus call system watchdog`
  returned status `running`, timeout `30`, frequency `5`, magicclose
  `false`; `/sys/class/watchdog/watchdog0/` showed `state=active`,
  `timeout=30`, `identity=qcom_wdt`; `/dev/watchdog` existed as char 10:130
  and was held open by procd. No custom petter or deadman was present.
- **SFP copper:** `OptTech OTSFP-TX` EEPROM read, `sgmii SFP module
  inserted`, `sfp1` `Link is Up - 1Gbps/Full`; sysfs `speed=1000`,
  `duplex=full`, `carrier=1`, `operstate=up`; SFP debugfs state
  `Module state: present`, `Device state: up`, `Main state: link_up`,
  `moddef0: 1`, `rx_los: 0`, `tx_fault: 0`, `tx_disable: 0`; SFP error
  counters (`rx_errors`, `tx_errors`, `rx_crc_errors`) were zero.
- **RB SPI sensor:** `hwmon0` name `rb_spi_ts`, `in0_label=VAUX`,
  `in0_input=50504` mV, `temp1_label=board`, `temp1_input=14555` m°C (in
  line with earlier 50.4–50.5 V / 11.7–14.6 °C readings); the two ath10k
  hwmons reported 32 °C and 30 °C. All six MTD partition SHA-256 hashes were
  byte-identical before and after the hwmon read cycle; no SPI/hwmon errors.
- **Wi-Fi/USB:** both radios came up as APs (`phy0` 2.4 GHz ch1 HT20,
  `phy1` 5 GHz ch36 VHT80); both joined `br-lan` with `ether1` and `sfp1`.
  The EP06-E enumerated on `usb1` with `option` `ttyUSB0–3`, `cdc-wdm0` and
  `wwan0`.

### LTE connectivity and cold-modem recovery

Without any test-supplied CFUN helper, the `mbim` WAN came up automatically
on APN `internet.yota` (IPv4): `wwan0` received an IPv4 address/gateway,
default route metric 10 was installed, DNS resolved `example.com`, `ping
8.8.8.8` was 0% loss (~44–46 ms), HTTP 204
(`http://connectivitycheck.gstatic.com/generate_204`) returned OK and HTTPS
204 (`https://www.google.com/generate_204`) returned OK. (As previously
observed, `ifstatus wan` still shows an empty `ipv4-address` list because
`mbim.sh` puts the address on the `wan_4` alias; `wwan0`, route and traffic
work.)

The final `gcom` helper was then exercised on a forced cold modem state:

1. `COMMAND="AT+CFUN=0" gcom -d /dev/ttyUSB2 -s /etc/gcom/runcommand.gcom`
   succeeded.
2. The modem USB device was re-enumerated by toggling
   `/sys/bus/usb/devices/1-1/authorized` from `1` to `0` and back to `1`;
   `cdc-wdm0` and `ttyUSB0–3` disappeared and reappeared.
3. `logread` recorded
   `user.notice ep06-cfun: /dev/ttyUSB2: AT+CFUN=1 applied` from the
   production hotplug script.
4. Netifd automatically reconnected `wan` ~20 s after re-enumeration
   (without manual `ifup`): IPv4 address/gateway and DNS returned, and DNS,
   ping 8.8.8.8, HTTP 204 and HTTPS 204 checks all passed again.

Cleanup: no flash writes; `stop-ram-bench.sh` rebooted back to RouterOS.
RouterOS reported `boot-device: nand-if-fail-then-ethernet`, health
50.5 V / 15 °C, and `lte1` running with `AT+CFUN: 1` on the B1/EARFCN 200/
PCI 58 cell; the Pi netboot server was stopped and temporary addresses/ports
were removed.

## Remaining pre-production gates

Still pending before treating the image as production: flash install via
`sysupgrade -n`, 10 cold boots from flash, sysupgrade/failsafe, RouterBOOT
Netinstall recovery, reset button, laptop/2×2/11ac/DFS/WPA3 Wi-Fi retest,
fiber 1000BASE-X loopback validation and eSIM/IPv6/roaming-attach tests
(not available locally). Keep the offline full flash backup and recovery
runbook available.
