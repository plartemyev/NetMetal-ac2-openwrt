# LTE, miniPCIe and thermal RAM validation

Date: 2026-12-24. Target: NetMetal ac² (`RBD23UGS-5HPacD2HnD`), netbooted
OpenWrt snapshot initramfs (Linux 6.18.68) on a private test overlay and a
test-only DTB variant; no flash writes. RouterOS 7.25.2 was restored at the
end. While NetMetal was RAM-booted, the Archer C7 held VRRP MASTER and served
the production LAN, so production traffic did not depend on these tests.

Device-unique identifiers and raw logs are kept privately (not committed).
The test-only DTB replaced the GPIO51 miniPCIe-power and GPIO49 LTE-reset hogs
with two GPIO LEDs so the lines could be toggled from userspace; the tracked
board patch was not changed.

## Summary

- Quectel EP06-E (`EP06ELAR03A08M4G`, MBIM) attaches and passes IPv4 data
  under OpenWrt using the YOTA APN; throughput is in the same range as
  RouterOS on the same weak B1 cell.
- Only one cell is campable in this location (FDD LTE B1, EARFCN 200, PCI 58).
  Cell locks to the B8 and other B1 neighbours are accepted by the modem but
  do not register; B3 is not present.
- The home PDN is IPv4-only (`pdptype=ipv4v6` still negotiates IPv4;
  `pdptype=ipv6` fails to connect). No roaming network is available locally;
  roaming policy was exercised without leaving home registration.
- SIM PIN is disabled and the SIM rejected enabling a PIN
  (`+CME ERROR: 16`). The EP06 `umbim pinstate` "pin2" quirk does not block
  MBIM connection because `umbim` exits 3, while `mbim.sh` treats only exit 2
  as PIN required.
- miniPCIe power (GPIO51) and modem reset (GPIO49) are hardware-validated:
  both cause a clean USB disconnect/re-enumeration in ~7 s. The EP06 comes
  back at `AT+CFUN=0` after either event (and after RouterOS left it at
  CFUN=0); OpenWrt needs an automatic `AT+CFUN=1` action before MBIM can
  register, provided by the local production carry `openwrt-0004` and
  RAM-validated on 2026-12-25.
- 1 h thermal/load test (4-core CPU load, LTE ping/HTTP checks): load ~4.1,
  ath10k hwmon temperatures max 35 °C / 32 °C, no thermal throttling, no
  oops/panic, 3622/3622 LTE pings received, 12/12 HTTP 204 checks passed.

## Modem and cell baseline

Quectel EP06-E, USB `2C7C:0306`, MBIM (`AT+QCFG="usbnet",2`), firmware
`EP06ELAR03A08M4G`. SIM home operator YOTA, no PIN enabled. RouterOS `lte1`
uses APN `internet.yota` with no authentication and `allow-roaming=no`.

RouterOS `/interface lte cell-monitor lte1` (30 s) observed:

| Band | EARFCN | PCI | RSRP (dBm) | RSRQ (dB) | Notes |
| --- | --- | --- | --- | --- | --- |
| B1 | 200 | 58 | -110..-114 | -5..-7 | serving cell |
| B8 | 3600 | 210 | -121..-123 | -9..-14 | neighbour |
| B8 | 3600 | 503 | -127..-130 | -17..-20 | neighbour |
| B1 | 200 | 204 | -128 | -19 | neighbour |
| B1 | 200 | 501 | -135 | -20 | neighbour |

No B3 cell was observed. The serving cell is 10 MHz wide; no carrier
aggregation was seen.

## APN, PIN and roaming policy

OpenWrt `network.wan.proto='mbim'`, `device='/dev/cdc-wdm0'`,
`pdptype='ipv4'`, `metric='10'`:

| Test | Result |
| --- | --- |
| APN `internet.yota`, no auth | Connects in ~5 s; IPv4 address, DNS and ping work |
| APN `internet.mts.ru`, PAP auth (old overlay) | Also connects and passes data |
| Wrong APN (`wrong.apn.invalid`) | Still connects; YOTA network accepts it and assigns an address (`AT+CGCONTRDP` shows the requested APN) |
| Empty APN | netifd `mbim.sh` fails immediately with `No APN specified`/`NO_APN` |
| IPv6 (`pdptype=ipv4v6`) | MBIM connect returns `iptype: 0001 - ipv4`; only link-local `fe80::` on `wwan0`, no IPv6 route |
| IPv6 only (`pdptype=ipv6`) | `Failed to connect bearer`, interface stays down |
| Roaming (`allow_roaming` 0/1; modem `AT+QCFG="roamservice"` 255/1/2) | Accepted, registration remains home YOTA; no roaming network locally to test attach |
| PIN state | `AT+CPIN?` READY; `AT+CLCK="SC",2` = 0; `umbim pinstate` reports `required pin: 3 - pin2` (exit 3), connection proceeds |
| Enabling SIM PIN | Rejected by SIM with `+CME ERROR: 16`; PIN remains disabled |

`ifstatus wan` reports an empty `ipv4-address` list even though `wwan0` has
the address and default route (the proto creates a `wan_4` alias); data
connectivity is unaffected.

## Band policy and cell pinning

EP06 band query before testing: `AT+QCFG="band"` =
`0x8d0,0x1a0880800d5,0x0`; the LTE mask `0x1a0880800d5` enables
B1/3/5/7/8/20/28/32/38/40/41 (all EP06-E bands).

Firmware quirk on `EP06ELAR03A08M4G`: `AT+QCFG="band",0,<hex>,<effect>`
must be written with hex **without** `0x` and `effect=1` for immediate use.
`AT+QCFG="band",0,0x1,0` returned OK but stored `0x40000000` and dropped
service; `AT+QCFG="band",0,1a0880800d5,1` restored service immediately.

| Band mask | Result |
| --- | --- |
| B1 only (`1`) | Registers on B1 EARFCN 200 PCI 58 |
| B8 only (`80`) | No LTE serving cell / No Service |
| B3 only (`4`) | No Service (no B3 available) |
| All bands (`1a0880800d5`) | Restored; back on B1 PCI 58 |

Cell lock was applied with `AT+QNWLOCK="common/4g",1,<EARFCN>,<PCI>` and
the MBIM WAN was restarted after each change:

| Cell (band/EARFCN/PCI) | Lock command | Result |
| --- | --- | --- |
| B1 / 200 / 58 | OK | Registers on B1 PCI 58; IPv4 and traffic work |
| B8 / 3600 / 210 | OK | Search fails; No Service; no IP |
| B8 / 3600 / 503 | OK | Search fails; No Service; no IP |
| B1 / 200 / 204 | ERROR | Lock not accepted |
| B1 / 200 / 501 | OK | Search fails; No Service |
| B3 / 1575 / 326 | ERROR | Not available / out of range |

`AT+QNWLOCK="common/4g",0` clears the lock and persists only in modem state;
it returned ERROR once immediately after a failed lock attempt and succeeded
on retry after a short wait (`AT+CFUN=0/1` was also used during recovery).
Cell pinning is therefore not useful at this location: only the already-
serving cell B1 PCI 58 is usable.

## Throughput

10 s `iperf3` from the LAN through the router's LTE WAN (1 stream unless
noted); RouterOS and OpenWrt were measured sequentially on the same serving
cell (B1 EARFCN 200 PCI 58, RSRP -110..-114 dBm, SINR 15..17 dB).
The private endpoint is a self-hosted Russian iperf3 server; the others are
public Russian iperf3 servers.

| Endpoint | OpenWrt DL (Mbit/s) | OpenWrt UL | RouterOS DL | RouterOS UL |
| --- | --- | --- | --- | --- |
| private RU (1 stream) | 21.28 | 3.83 | 12.27 | 4.84 |
| private RU (4 streams) | 16.67 | 3.49 | 13.63 | 5.38 |
| st.nn.ertelecom.ru:5202 | 12.58 | 4.28 | 12.48 | 3.96 |
| spd-rudp.hostkey.ru:5209 | 13.73 | 4.17 | 8.49 | 0.58* |
| mskst.st.mtsws.net:3333 | 12.90 | 4.62 | 7.13 | 3.11 |

\*Hostkey upload was an outlier; an earlier pre-netboot RouterOS 5 s
quick check saw 14-20 Mbit/s DL on public endpoints. An earlier OpenWrt
run with the old `mts` APN measured 19.4/3.94 Mbit/s on the private endpoint.

Run-to-run variance on this weak cell is large (~2x); both OSes land in
roughly 7-21 Mbit/s DL and 3-5 Mbit/s UL. The bottleneck is the radio link
(B1 10 MHz, weak RSRP, no usable second cell/CA), not the OS; no OpenWrt
throughput regression was observed.

## miniPCIe power-cycle and reset

The test DTB exposed GPIO51 (`test-mpcie-power`, active-high enable,
default on) and GPIO49 (`test-lte-reset`, active-high reset, default off):

- Power off (GPIO51 low) for 5 s: `usb 1-1` disconnected, `option` serial
  ports `ttyUSB0..3`, `cdc-wdm0` and `wwan0` disappeared.
- Power on (GPIO51 high): USB re-enumerated after ~7 s; `ATI` returned
  `Quectel EP06 EP06ELAR03A08M4G`.
- Reset asserted (GPIO49 high) for 2 s and released: same clean USB
  disconnect/re-enumeration in ~7 s.
- After either power-cycle or reset, the modem came back at `AT+CFUN=0`;
  netifd/MBIM retries failed with `Subscriber registration failed (code 1)`
  until `AT+CFUN=1` was sent. With `AT+CFUN=1` and `ifup wan`, it registered
  on B1 PCI 58, obtained IPv4 and passed ping.
- A test-only `/etc/hotplug.d/usbmisc/10-ep06-cfun` helper that sends
  `AT+CFUN=1` when `cdc-wdm0` appears made a later power-cycle recover
  to the serving cell; a manual `ifup wan` still brought the bearer up.

The tracked DTS keeps GPIO51 and GPIO49 as hogs (GPIO51 high, GPIO49 low) so
the modem is powered and out of reset on normal boot. Automatic `AT+CFUN=1`
recovery after a modem reset/power-cycle is provided by the local production
carry patch `patches/openwrt-0004-ipq40xx-add-local-EP06-CFUN-trigger.patch`
(`comgt` + board/USB-ID-guarded `/etc/hotplug.d/usbmisc/10-ep06-cfun` using
`gcom`), intentionally kept out of the upstream board patch. The `gcom`-based
final helper was RAM-validated on 2026-12-25 on the rebased production image:
after forcing `AT+CFUN=0` and re-enumerating the modem USB device, the
hotplug script logged `AT+CFUN=1 applied`, MBIM `wan` reconnected
automatically in ~20 s (no manual `ifup`), and DNS/ping/HTTP(S) checks
passed (`docs/production-image-validation.md`).

## 1 h thermal/load stability

Run for ~1 h (120 samples every 30 s, 3593 s sampled, 3623 s loop) under
OpenWrt RAM boot: 4× `yes >/dev/null` CPU load, continuous 1 Hz ping through
LTE to a Russian endpoint, HTTP 204 check every 5 minutes, Wi-Fi APs up.

| Metric | Result |
| --- | --- |
| Load average | stabilized ~4.1 (load1 avg 4.06, max 4.51; end 4.10/4.12/4.04) |
| hwmon0 (ath10k) temperature | 31-35 °C, avg 32.6 °C |
| hwmon1 (ath10k) temperature | 30-32 °C, avg 30.9 °C |
| Thermal cooling devices | cur_state 0 throughout (no throttling) |
| CPU frequency | 716000 kHz on all CPUs in every sample |
| LTE ping | 3622/3622 replies, no loss; RTT min/avg/max 38.8/52.4/1088.3 ms, p95 73.0 ms |
| HTTP 204 checks | 12/12 OK |
| Memory | MemTotal 245 MB, MemAvailable ~92 MB at end |
| Kernel | no oops/panic/USB/LTE/thermal errors |

The only recurring kernel messages were the pre-existing ath10k
"peer ... unicast frames keep failing, resetting its tx block-ack session"
messages from Wi-Fi clients associated to the test AP; they also occurred
before the load test and did not affect LTE or system stability.

OpenWrt has no `rb-spi-ts` driver for the board SPI temperature/voltage
sensor, so there is no board thermal zone in `/sys/class/thermal`;
ath10k hwmon temperatures and thermal cooling states were used as telemetry.
RouterOS `/system health` reported ~14-15 °C board temperature before and
after the run.

## Remaining items

- eSIM support and EP06 `03A08`/`04A22+` firmware qualification remain
  pending (no physical eUICC available).
- IPv6, actual roaming attach and a PIN-protected SIM could not be
  exercised with the installed SIM/network; the network is IPv4-only here
  and the SIM rejected enabling PIN.
- Automatic `AT+CFUN=1` after modem reset/power-cycle is implemented in the
  local production carry `patches/openwrt-0004-...` (not the upstream board
  patch) and the `gcom`-based hotplug helper has been RAM-validated on the
  final production patch set (2026-12-25; see
  `docs/production-image-validation.md`); a quick recheck is still part of
  the flashed-image validation.
- Flash install, cold boots, sysupgrade/failsafe, reset button, fiber
  1000BASE-X loopback and laptop Wi-Fi retest remain outside this RAM
  session; physical UART validation is skipped and UART is omitted from the
  board DTS.
