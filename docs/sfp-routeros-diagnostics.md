# SFP copper-module diagnostics from RouterOS

Captured 2026-12-23 on the NetMetal ac² (`RBD23UGS-5HPACD2HnD`) running
RouterOS 7.25.2. This is the working baseline for making the same copper
SFP module work under OpenWrt.

## Test setup

- SFP cage interface: `sfp1` (RouterOS `switch=switch1`, Atheros-8327 switch
  chip; bridge member of `local` together with `ether1`).
- Inserted module: **OptTech OTSFP-TX** copper RJ45 SFP (1000BASE-T).
- Link partner: TP-Link Archer C7 v5 port 1 (WAN), OpenWrt 25.12.6, itself a
  1000BASE-T port; C7 reports `link:up speed:1000baseT full-duplex auto`.
- The SFP cage was unlinked before the cable was connected:
  `status: no-link`, `sfp-module-present: yes`, `sfp-rx-loss: yes`.
  With the link partner connected: `status: link-ok`, `rate: 1Gbps`,
  `full-duplex: yes`, `sfp-rx-loss: no`.

## RouterOS interface configuration

`/interface ethernet print detail` (sfp1 entry):

```text
1  RS name="sfp1" default-name="sfp1" mtu=1500 l2mtu=1598
      mac-address=DC:2C:6E:3F:08:6A orig-mac-address=DC:2C:6E:3F:08:6A
      arp=enabled arp-timeout=auto arp-accept=no loop-protect=default
      loop-protect-status=off loop-protect-send-interval=5s
      loop-protect-disable-time=5m auto-negotiation=yes
      advertise=10M-baseT-half,10M-baseT-full,100M-baseT-half,100M-baseT-full,
         1G-baseT-half,1G-baseT-full tx-flow-control=off rx-flow-control=off
      bandwidth=unlimited/unlimited switch=switch1 sfp-ignore-rx-los=no
      sfp-shutdown-temperature=95C
```

Switch and bridge integration:

```text
/interface ethernet switch print detail
0  name="switch1" type=Atheros-8327 mirror-source=none mirror-target=none
   cpu-flow-control=yes

/interface ethernet switch port print detail
1  R name="sfp1" switch=switch1 vlan-mode=disabled vlan-header=leave-as-is
     default-vlan-id=auto

/interface bridge port print detail (sfp1)
interface=sfp1 bridge=local priority=0x80 hw=yes pvid=1
frame-types=admit-all ingress-filtering=yes trusted=yes
```

RouterOS log entries:

```text
2026-12-23 19:45:00 interface,info sfp1 detect SLAVE
2026-12-23 19:45:00 interface,info sfp1 link up (speed 1G, full duplex)
```

## `/interface ethernet monitor sfp1 once`

Full monitor output while linked to the C7:

```text
                               name: sfp1
                             status: link-ok
                   auto-negotiation: done
                               rate: 1Gbps
                        full-duplex: yes
                    tx-flow-control: no
                    rx-flow-control: no
                          supported: 10M-baseT-half
                                     10M-baseT-full
                                     100M-baseT-half
                                     100M-baseT-full
                                     1G-baseT-half
                                     1G-baseT-full
                                     1G-baseX
                        advertising: 10M-baseT-half
                                     10M-baseT-full
                                     100M-baseT-half
                                     100M-baseT-full
                                     1G-baseT-half
                                     1G-baseT-full
           link-partner-advertising: 10M-baseT-half
                                     100M-baseT-half
                                     100M-baseT-full
                 sfp-module-present: yes
                        sfp-rx-loss: no
                           sfp-type: SFP/SFP+/SFP28/SFP56
                 sfp-connector-type: RJ45
                       sfp-encoding: 8B/10B
  sfp-link-length-copper-active-om4: 100m
                    sfp-vendor-name: OptTech
             sfp-vendor-part-number: OTSFP-TX
                sfp-vendor-revision: F
                  sfp-vendor-serial: Y2503260003
             sfp-manufacturing-date: 25-03-26
                    eeprom-checksum: good
                             eeprom: 0000: 03 04 22 00 00 00 08 00  00 00 00 01 0d 00 00 00  .."..... ........
                                     0010: 00 00 64 00 4f 70 74 54  65 63 68 20 20 20 20 20  ..d.OptT ech
                                     0020: 20 20 20 20 00 00 00 00  4f 54 53 46 50 2d 54 58      .... OTSFP-TX
                                     0030: 20 20 20 20 20 20 20 20  46 20 20 20 00 00 00 85           F   ....
                                     0040: 00 10 00 00 59 32 35 30  33 32 36 30 30 30 33 20  ....Y250 3260003
                                     0050: 20 20 20 20 32 35 30 33  32 36 20 20 00 00 00 70      2503 26  ...p
                                     0060: 00 00 11 36 12 f0 85 1b  4a c9 0d b4 e1 a7 85 b0  ...6.... J.......
                                     0070: 26 9c 1f 00 00 00 00 00  00 00 00 00 90 2d b2 58  &....... .....-.X
                                     0080: 00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  ........ ........
                                     *
```

Notes:

- The module EEPROM reports a copper RJ45 1000BASE-T SFP with 8B/10B
  encoding, 100 m copper reach, and a good `CC_BASE` checksum. RouterOS did
  not report optical DDMI fields (temperature/voltage/bias/power) for this
  copper module.
- `supported` includes `1G-baseX`, but `advertising` only lists 10/100/1G
  baseT modes and `link-partner-advertising` lists only 10/100 modes even
  though the actual negotiated link is 1 Gbps full duplex. Treat the
  RouterOS partner-advertising field as incomplete/quirk for this combo SFP
  port; the negotiated state and the C7 switch counters are authoritative.
- RouterOS does not expose the internal QCA8072 SerDes/PHY interface mode
  or PHY registers through this CLI; the operational proof is the linked
  `sfp1` and passing traffic below.

## Interface counters

`/interface ethernet print stats where name="sfp1"` after the throughput
tests (cumulative counters include several GB of test traffic):

```text
                    name:          sfp1
          driver-rx-byte: 2 618 595 211
        driver-rx-packet:     1 846 665
          driver-tx-byte: 1 968 379 628
        driver-tx-packet:     1 323 125
                rx-bytes: 2 625 981 781
            rx-too-short:             0
            rx-too-long:              0
            rx-fcs-error:             0
          rx-align-error:             0
             rx-fragment:             0
             rx-overflow:             0
                tx-bytes: 1 973 672 034
                tx-too-long:              0
                tx-pause:                 0
                tx-underrun:              0
            tx-collision:             0
  tx-excessive-collision:             0
   tx-multiple-collision:             0
     tx-single-collision:             0
   tx-excessive-deferred:             0
             tx-deferred:             0
       tx-late-collision:             0
```

All error/drop counters stayed zero; packet counters moved on both RX and TX
during the tests.

## Throughput baseline

Measured 2026-12-23 with `iperf3` over the copper SFP link:

| Path / endpoint | Result |
| --- | --- |
| Archer C7 LAN baseline (rpi4 ↔ C7) | ~213 Mbit/s (MIPS CPU-limited) |
| C7 WAN endpoint ↔ rpi4 through NetMetal L2 bridge | ~240 Mbit/s one way, ~294 Mbit/s the other (C7 CPU-limited) |
| RouterOS-routed path, bulk C7 port 1 → SFP → NetMetal `sfp1` RX | **866–889 Mbit/s** TCP single stream |
| RouterOS-routed path, bulk NetMetal `sfp1` TX → SFP → C7 port 1 RX | **617–620 Mbit/s** TCP single stream; ~599 Mbit/s aggregate with 4 streams |

The C7 was used as a hardware switch for the RouterOS-routed measurements so
its CPU did not limit the result; the traffic entered/exited through the SFP
cage and both C7 port 1 and RouterOS `sfp1` byte counters increased by the
corresponding amounts. The lower TX-direction number is with RouterOS routing
in the path (likely CPU/IRQ asymmetry); the link itself negotiated 1 Gbps full
duplex and reported no errors. All temporary routing/switch changes used for
the test were reverted afterwards.

## 100BASE-TX link test

On 2026-12-23/24 the Archer C7 WAN port was forced to advertise only 100BASE-TX
while the copper SFP was connected to it:

- RouterOS `sfp1 advertise=100M-baseT-full` alone did not change the link.
- Forcing the Archer WAN internal PHY (PHY0) through MDIO with
  `/tmp/mii eth0 0 4 0x0101`, `/tmp/mii eth0 0 9 0x0000`,
  `/tmp/mii eth0 0 0 0x1200` made Archer port 1 link at
  `100baseT full-duplex auto`.
- `tcpdump` on Archer `eth0.2` captured bidirectional ARP over the SFP:
  requests from NetMetal `sfp1` (`dc:2c:6e:3f:08:6a`) to `10.77.0.1` and
  replies from Archer WAN (`b0:be:76:6b:74:f4`) to the NetMetal `sfp1` MAC.
  ICMP ping from RouterOS timed out, likely due to the Archer WAN firewall, but
  the ARP exchange proves L2 traffic passed at 100 Mbit/s.
- RouterOS `/interface ethernet monitor sfp1 once` still reported `rate: 1Gbps`
  and stale partner advertisements during this test, so the RouterOS SFP
  monitor speed fields are not authoritative for this module; use the Archer
  port state and traffic capture.
- Archer PHY0 was restored to `reg4=0x0de1`, `reg9=0x0200`, reset `reg0=0x1200`;
  Archer port 1 returned to `1000baseT full-duplex auto`.

This shows the module can pass traffic with a 100BASE-TX copper link under
RouterOS and should be accounted for when reproducing RouterOS behaviour in
OpenWrt.

## What this means for OpenWrt

- RouterOS proves that the QCA8072 combo PHY, SFP cage wiring, control GPIOs
  (`mod-def0`, `rx-los`, `tx-disable`) and I²C EEPROM path all work with this
  copper 1000BASE-T SFP module at 1 Gbps full duplex and pass multi-Gbit
  traffic. The OpenWrt failure is not a hardware or pinout failure.
- The module EEPROM advertises 1000BASE-T (and 8B/10B encoding), so Linux's
  generic `sfp_select_interface()` selects `PHY_INTERFACE_MODE_SGMII`.
  In-tree `qca807x_sfp_insert()` currently accepts only `1000BASEX` and
  `100BASEX`, so OpenWrt rejects the module with
  `Incompatible SFP module inserted`. OpenWrt parity needs the `qca807x` SFP
  path to support SGMII/1000BASE-T copper modules (or a board-specific
  override) while keeping the 1000BASE-X fiber path validated separately.
- Use this baseline when validating the OpenWrt fix: `ethtool -m sfp1` should
  match the EEPROM above, link should negotiate 1 Gbps full duplex, RX/TX
  counters should move with zero FCS/align errors, and `sfp-rx-loss` should
  clear when the copper link partner is up.

## OpenWrt copper-SFP validation cross-reference (2026-12-24)

The same OptTech OTSFP-TX module was later validated under OpenWrt 6.18.68
RAM boots: `tx-disable-gpios` must be `GPIO_ACTIVE_LOW` on GPIO27 and
`qca807x_sfp_insert()` must accept `PHY_INTERFACE_MODE_SGMII`; stock in-tree
QCA8072/SFP handling then links at 1 Gbps/full. Negative control without the
SGMII acceptance patch rejects the module as expected. Throughput under
OpenWrt: `iperf3` via Archer C7 CPU endpoint 290 Mbit/s (devVM→C7) /
248 Mbit/s (C7→devVM), C7 CPU-limited; with C7 switch hairpin and OpenWrt
endpoint single-stream 756.9 Mbit/s push / 935.2 Mbit/s pull and 4-stream
aggregate ~919 Mbit/s both directions, zero error counters. See
`docs/sfp-routeros-behavior-spec.md`,
`docs/sfp-cleanroom-implementation.md` and the patches under `patches/` for
details; physical hotplug was RAM-validated on 2026-12-24, while fiber
1000BASE-X loopback remains pending.
