# RouterOS 7.25.2 copper-SFP behavior specification (clean-room)

Offline reverse-engineering output for the MikroTik NetMetal ac² (`RBD23UGS-5HPacD2HnD`)
QCA8072 combo/SFP port. Scope: what RouterOS 7.25.2 does at the driver and
hardware-visible register level for QCA8072 PHY4/package PHY5, the SFP cage and
the inserted OptTech `OTSFP-TX` copper 1000BASE-T module, and what an
independent OpenWrt implementation must reproduce.

Derived only from offline artifacts: RouterOS 7.25.2 ARM kernel modules,
`dtb_config.dts`, the existing diagnostics/research notes and prior hardware
register observations. No hardware was contacted and no vendor source/comments
are reproduced; pseudocode and register constants are behavioural facts.

Device-unique values (MAC addresses, serial numbers, calibration data) are
intentionally omitted.

## Confidence labels

- **verified** — direct runtime observation, or unambiguous disassembly /
  symbol+relocation evidence.
- **derived** — strong inference from the binary, DTB or the runtime captures;
  consistent with all evidence, but not directly observed on the wire.
- **open** — not established offline; needs a hardware experiment.

## Citation convention

Addresses are ARM32 link addresses in the module `.text` (before module load).
File offset = `.text` file base + address:

| Module | `.text` file base | `.rodata` file base | `.data` file base |
| --- | --- | --- | --- |
| `phy_helper.ko` | `0x3ac` | `0xd1c4` | `0xe3f8` |
| `ath8327.ko` | `0x40` | `.rodata.str1.1` `0x64d4` | `0x601c` |
| `switch.ko` | `0x28c` | `.rodata.str1.4` `0x927c` | `0x89fc` |
| `dakota_eth.ko` | `0x34` | `0x1600` | `0x192c` |

Module paths are under `tmp/re/routeros-npk/lib/modules/5.6.3/`.
Example: `ath8327_reset+0x1b8 = 0x3e60` is file offset `0x40 + 0x3e60 = 0x3ea0`.

---

## 1. RouterOS code path and object binding

### 1.1 Platform, switch and port binding — verified

1. `dakota_eth.ko` (`qcom,ess-edma`) probes the IPQ4019 ESS EDMA platform device.
   In `edma_axi_probe` (`dakota_eth.ko`, `@0x2fc`, file `0x330`) it:
   - allocates the switch/EDMA netdev (`alloc_switchdev`),
   - parses DT `port_map` and reads it into an allocated array
     (`of_property_read_variable_u32_array`, `@0x38c`; vendor DTB value
     `<0x03 0x20004 0xffffffff>`),
   - calls `switch_init_add_overhead(r0 = netdev+0x580, port_map, mac, 0)`
     (`@0x5f0`).
2. `switch.ko:switch_init_add_overhead` (`@0x7de0`, file `0x806c`) selects the
   switch type by numeric id 7 and calls the `ath8327` type callbacks. Its
   `port_map` path (`@0x843c` in `switch.ko`) decodes each non-`0xffffffff`
   entry as:
   - high 16 bits: port flags (bit 1 = `sfp`; entry `0x20004` gives flags `0x2`),
   - low 16 bits: external port/PHY base number.
   For switch type id 7 the stored switch MAC port number is incremented by one
   (`@0x2888` in the port-creation helper at `switch.ko:0x27a8`), so:
   - entry `0x03` -> switch MAC port 4, flags 0, PHY addr 3 = `ether1`;
   - entry `0x20004` -> switch MAC port 5, flags `0x2` (SFP), PHY addr 4 = `sfp1`.
   The port object is at `netdev+0x580`; the embedded `struct phy` is at
   `port+4 = netdev+0x584`; flags are at `port+0x680 = netdev+0xc00`, port
   number at `port+0x682`, switch parent pointer at `port+0x684`.
   Note: `dakota_eth.ko` contains no strings/imports for the other vendor DTB
   EDMA properties (`qcom,forced_speed`, `qcom,forced_duplex`,
   `qcom,poll_required`, `qcom,wan_port_id_mask`); in the disassembled module
   only `port_map` is read.
3. Port PHY ops are not selected by DT PHY compatible for this board. The
   port-creation helper (`switch.ko:@0x28dc`, file `0x2b68`) stores
   `switch_type->phy_ops` (type+0x30) into `phy->ops`. For `ath8327.ko`, the
   switch type struct begins at `.data+0xb4` (file `0x60d0`) and type+0x30
   points to an inline PHY-ops struct at `.data+0x19c` (file `0x61b8`):
   - `base = phy_atheros_ops` (`.data+0x9c` in `phy_helper.ko`),
   - `init = ath8327_init` (`@0x52e4`),
   - `enable = ath8327_enable` (`@0x157c`),
   - `disable = ath8327_disable` (`@0x22bc`),
   - `set_settings = ath8327_set_settings` (`@0x253c`),
   - `get_settings = ath8327_get_settings` (`@0x4f74`),
   - `read_eeprom = ath8327_read_eeprom` (`@0x1474`).
   `phy_atheros_ops` inherits from `phy_default_ops` and adds
   `init = phy_atheros_init` (`@0x3d2c`) and `enable = phy_atheros_enable`
   (`@0x3534`); `set_settings/get_settings` resolve to
   `phy_default_set_settings` (`@0x179c`) / `phy_default_get_settings` (`@0xabc`).
4. QCA8072 package control PHY5 is **not** a `struct phy` or a Linux
   mdio/phylib device in RouterOS. It is accessed directly by raw C22 MDIO
   writes from `ath8327_reset` and its local helper at `0x1dac`. Likewise all
   five QCA8072 addresses (0..4) are calibrated directly by `ath8327_reset`.
5. The phy_helper SFP state machine (`phy_sfp_*`, `sfp_of_init`,
   `phy_sfp_create`, the EEPROM module-quirk parser at
   `phy_sfp_fsm_state_module_probe @0xa42c`) is **not attached** to this port:
   - `switch_init_add_overhead`'s `port_map` path calls the port-creation helper
     at `0x27a8` with no DT port node, so `sfp_of_init` is never called and
     `port+0x25c` stays 0;
   - `phy_setup` (`phy_helper.ko:@0xe6c`, file `0x1218`) sets flag bit 1 of
     `phy->flags` (`phy+0x13c`) and only creates an SFP FSM if bit 7 (`0x80`)
     was already set; nothing in the port_map path sets bit 7. Hence
     `phy_sfp_create` is skipped and the FSM/quirk table is inactive for
     `sfp1`. The SFP cage is handled by `ath8327.ko` itself.

### 1.2 SFP cage GPIO/I2C setup — verified

`ath8327_start` (`ath8327.ko:@0x37f4`, file `0x3834`) runs in
`switch_pre_start` (after a second `ath8327_reset`, before port enable):

- Board detection via `get_hcfg(23)` selects a board descriptor. For
  `d23-dk` it selects `.data+0x40` (file `0x605c`) and sets
  `priv+0x608 = 1` (skip the legacy `%s-sfp-led` LED classdev).
  Board descriptor fields (`ath8327.ko .data+0x40`):
  | Offset | Value | Meaning |
  | --- | --- | --- |
  | `+0x00` | 27 | `tx-disable` GPIO |
  | `+0x04` | `0xffffffff` | no `tx-fault` GPIO |
  | `+0x08` | 25 | `rx-los` GPIO (input) |
  | `+0x0c` | 24 | module-detect (`mod-def0`) GPIO (input) |
  | `+0x10` | 34 | I2C SCL (second lookup entry, index 1) |
  | `+0x14` | 35 | I2C SDA (first lookup entry, index 0) |
  | `+0x18` | 1 | polarity/value byte used by TX-disable writes |
  | `+0x1c` | ptr | GPIO chip label `"1000000.pinctrl"` |
- Requests GPIO27 (`"sfp tx disable"`), GPIO24 (`"sfp module detect"`),
  GPIO25 (`"sfp rx lose"`), sets TX-disable direction output with raw value
  `board[0x18] ^ 1 = 0`, and module-detect/rx-loss as inputs
  (`@0x3930..0x3a20`).
- Registers GPIO lookup entries for device `"i2c-gpio.0"` (chip label
  `"1000000.pinctrl"`, GPIO35 index 0 / GPIO34 index 1, flags open-drain) and
  registers platform device `"i2c-gpio"` (`@0x3a24..0x3a90`), then initialises
  the embedded `struct i2c_sfp` at `ath8327_priv+0x358`
  (`i2c_sfp_reset`, `@0x3aa4`) and stores I2C adapter number 0 at
  `priv+0x45c` (`@0x3ab4`).
- `switch_post_start` / port open call `phy_enable` per port; for `sfp1` this
  reaches `ath8327_enable`.

### 1.3 Boot / port state machine — verified/derived

1. **Probe** (`dakota_eth` probe -> `switch_init_add_overhead`):
   - create both ports (section 1.1),
   - call `ath8327_reset` (section 2.1) — package/PHY calibration and initial
     port PHY configuration,
   - call `phy_setup` per port -> `ath8327_init` -> `phy_atheros_init` ->
     `phy_default_init` (`phy_helper.ko:@0xa90`): computes default advertised
     link modes for 10/100/1000BASE-T (`phy_default_set_adv @0x7ac`, mask
     `0x2ff` because the switch core sets `phy+0x14` bit 2 = 1000 capable at
     `switch.ko:@0x2964`), then `phy_default_disable` writes PHY BMCR
     `0x0800` (power down) (`phy_helper.ko:@0x3dc`, file `0x788`).
2. **Master interface open** (`dakota_eth:edma_open` -> `switch_pre_start`):
   - calls `ath8327_reset` again,
   - calls `ath8327_start` (GPIO/I2C setup above),
   - `switch_post_start` / port open calls `phy_enable` for visible up ports.
3. **SFP port open** (`phy_enable` -> `ath8327_enable`, section 2.2):
   - TX-disable raw value = `board[0x18] = 1`,
   - PHY4 register 31 = `0x0503`,
   - base enable chain: QCA8072 reset/wake, BMCR `0x1200`, EEE disable writes.
4. **SFP insertion / removal** (verified via disassembly, derived timing):
   - No GPIO interrupt is registered for module-detect or LOS; both are polled
     inside `ath8327_get_settings` during the periodic PHY poll (section 2.5).
   - On a polling pass where module-detect GPIO24 reads raw 0 (present) and
     the previously cached module-present status (`phy+0x4c` bit 0, the cached
     copy of `settings[0x18]`) is 0:
     - if EEPROM checksum-valid flag (`phy+0x13c` bit 5) is clear, call
       `phy_read_eeprom(phy, phy+0x144, phy+0x144)`; with no SFP FSM attached
       this takes its raw-read path and calls `ath8327_read_eeprom` (section
       3.2), which fills `phy+0x144..0x243` via `i2c_sfp_try_get`; checksum bytes
       `0x3f`/`0x5f` are checked and bit 5 is set if valid;
     - if bit 5 is set, run the EEPROM mode-selection block (section 2.4) and
       restart QCA PHY4 autonegotiation if BMCR bit 12 is set;
     - set settings status bit 0 (module present). If the EEPROM read failed,
       that status bit is still set but the mode-selection block is skipped.
   - On removal (GPIO24 raw 1): call `i2c_sfp_reset(priv+0x358)` (clears the
     i2c EEPROM cache and its loaded flag), do not set module-present status,
     and skip the mode-selection block. Port disable (`phy_disable`) also
     clears the EEPROM-valid flag and wipes the cached settings/EEPROM copy
     (`phy_helper.ko:@0x1f8c..0x1fb0`); for a valid EEPROM, bit 5 stays set
     while the port remains enabled, so a remove+reinsert without a disable may
     reuse the previously cached image (derived quirk; an invalid EEPROM retries
     on the next insertion edge).
5. **Link-up/down**:
   - Host link status is derived from QCA8072 PHY4 BMSR (`reg1` bit 2) read by
     `phy_default_get_settings`, gated by `rx_los` when the raw flag bit 4 of
     `phy+0xc8` is clear (`ath8327_get_settings` at `@0x5154`). Module
     presence is reported as status bit 0 but is not ANDed into the link
     calculation in this function.
   - `ath8327_get_settings` sets settings link = 0 when `rx_los != 0` (under
     that flag condition); when link != 0 it forces speed = 1000 and duplex =
     full (or speed = 100 when cached EEPROM bytes trigger the 100BASE-FX
     heuristic, section 2.4).
   - Link changes are propagated by the generic `phy_poll` helper
     (`phy_helper.ko:@0x245c`) into the switch port callback, and
     `ath8327_link_changed` (`@0xf10`) updates the switch MAC port status
     register at switch-register offset `4*(port+0x1f)` (~`0x90` for MAC port
     5) with link/speed/duplex bits.
6. **Speed changes**:
   - No RouterOS code reads or programs the module's 88E1111. Copper speed
     changes are invisible to the host QCA8072/SFP status path; RouterOS keeps
     reporting the host port as 1 Gbps full duplex (verified by the stale
     `1Gbps` monitor during the forced 100 Mbit/s copper test), while the
     module negotiates the copper side itself.

---

## 2. Hardware-visible register behaviour

### 2.1 Primitives and addressing — verified

| Helper | Address | Operation |
| --- | --- | --- |
| direct C22 read | `ath8327.ko:0x5c` (`0x24` unlocked) | `mdio_read(phy_addr, reg)` (5-bit masks), via `ipq40xx_mdio_read` callback |
| direct C22 write | `ath8327.ko:0x9c` (`0x38` unlocked) | `mdio_write(phy_addr, reg, val)` |
| C22 reg0 write | `ath8327.ko:0x1d70` | locked `mdio_write(phy_addr, 0, val)` |
| indirect MMD read | `ath8327.ko:0x278` | `write reg 0x0d=devad; write reg 0x0e=reg; write reg 0x0d=devad|0x4000; read reg 0x0e` |
| indirect MMD7 write | `ath8327.ko:0x1b74` | `write reg 0x0d=7; write reg 0x0e=reg; write reg 0x0d=0x4007; read reg 0x0e; write reg 0x0e=val` |
| debug-port read | `ath8327.ko:0x1d0` | `write reg 0x1d=addr; read reg 0x1e` |
| debug-port write | `ath8327.ko:0x224` | `write reg 0x1d=addr; write reg 0x1e=val` |
| standard MMD write (`phy_helper`) | `phy_mmd_wr @0x71c` + helper `0x39c` | `write reg 0x0d=devad; write reg 0x0e=reg; write reg 0x0d=devad|0x4000; write reg 0x0e=val` |
| standard C22 access (`phy_helper`) | `phy_cl22_rd @0x1c8`, `phy_cl22_wr @0x260`, `phy_cl22_mod @0x318` | via embedded `switch_port_mdio_read/write` callbacks (`switch.ko:0xa84`, `0x86c`) |
| C22 reset helper | `phy_cl22_reset @0x348` | read reg0; clear bit 11 (`0x800`), set bit 15 (`0x8000`), write; poll bit 15 clear up to 1000 iterations with delay |

PHY addresses for this board: `phy base offset = 0` (`global+0x28` in
`ath8327` BSS, only set to 0x18 for the separate `450g-dk` board).
External port 4 (`ether1`) -> MDIO 3; external port 5 (`sfp1`) -> MDIO 4;
QCA8072 package control/PSGMII PHY -> MDIO 5. PHY MDIO address 31 (`0x1f`) is
used as the QCA807x broadcast/global target in `ath8327_reset`; register
`0x1f` is the per-PHY chip-configuration register addressed at PHY4 and at
broadcast address 31.

### 2.2 `ath8327_reset` — package/PSGMII and QCA8072 init

`ath8327_reset` (`ath8327.ko:@0x3ca8`, file `0x3ce8`; size 4812) has two
top-level branches. Exact binary check:

- `@0x3d10` (`e59f0f40`) loads literal pool word at `.text+0x4c58` (raw
  `0x00000949`; R_ARM_ABS32 relocation to `.rodata.str1.1+0x949`). Bytes at
  `.rodata.str1.1+0x949` are `71 63 6f 6d 2c 69 70 71 34 30 31 39 00` =
  `"qcom,ipq4019"`.
- `@0x3d18` is `ebfffffe` with an R_ARM_CALL relocation to undefined symbol
  `of_machine_is_compatible`; `@0x3d1c subs r4,r0,#0`; `@0x3d20 beq 0x4a24`.
  No other `of_machine_is_compatible` call or literal compatible string exists
  in the function (the later board checks use `get_hcfg(23)` model strings).
- `ath8327_start` repeats the identical check at `@0x382c..0x383c` using the
  same string literal (`@0x3b44`, raw `0x00000949`, same `.rodata.str1.1+0x949`)
  and the only other `of_machine_is_compatible` relocation in the module. Its
  result only controls `priv+4`: on match `movne r3,#0; strbne r3,[r4,#4]`
  clears the stats-monitor timer/switch-register gate; the SFP board selection
  and GPIO/I2C setup below (`@0x38c8..`) depend on `get_hcfg(23)` matching
  `"d23-dk"` (string at `hard_config` offset 212), not on this check.
- The dumped flash `dtb_config.dts` root compatible is
  `"qcom,ipq40xx-apdk01.1", "qcom,ipq40xx"`; no node in it has
  `"qcom,ipq4019"`. Standard Linux `of_machine_is_compatible` matches exact
  NUL-terminated root `compatible` entries, so `"qcom,ipq40xx"` is not a
  match. No loadable RouterOS module in the extracted NPK trees imports DT
  mutation helpers (`of_update_property`, `of_changeset`, etc.), and no live
  NetMetal RouterOS runtime FDT capture exists offline (the `running-fdt.dtb`
  in the probe captures is from a different hAP ac3 LTE6 probe boot).
- With standard `of_machine_is_compatible`, the check is therefore false and
  `@0x3d20` jumps to generic `0x4a24`. That branch performs the switch soft
  reset and skips the entire QCOM block (`@0x3d24..0x4434`: board/phy-base
  setup, PHY5 PSGMII package sequence, PHY4 reg31=`0x8500`, PHY0..4 packet
  calibration/MMD7 writes) and the per-port setup loop at `@0x4438..0x44a4`.
  Because that loop is skipped, `global+0x2c` stays BSS 0, so the later
  `if global+0x2c != 0` PSGMII MMIO writes at `@0x45c4..0x4644`
  (`0x1b4=0x2200`, `0x288=0x8380`) are skipped as well. The generic branch
  still reaches common switch initialization (`@0x4c54 -> 0x4658`), including
  the common per-port debug/reg4/BMCR block at `@0x4e78..0x4f70`; later port
  open still runs `ath8327_enable` (reg31=`0x0503`, PHY4 wake/BMCR, EEE
  writes) and the EEPROM status/mode path.
- No other RouterOS module supplies the skipped QCA807x package
  initialization: scanning all 291 `.ko` files in the extracted main + Wi-Fi
  NPK trees finds the distinctive `movw` immediates `0x2230`, `0x3230` and
  `0x8028` only in `ath8327.ko`. `phy_helper.ko` supplies only generic
  `phy_atheros_ops`/LED helpers; `dakota_eth.ko` only installs MDIO callbacks
  and switch registration; `switch.ko` only dispatches to the registered
  `ath8327` callbacks.
- Other RouterOS platform modules (`rb.ko`, `flash.ko`, `panics.ko`,
  `packet_hook.ko`, USB glue) also test `"qcom,ipq4019"`, so a platform-wide
  kernel/FDT compatibility alias or RouterBOOT FDT fixup is plausible, but the
  mechanism is not visible in any module and the RouterOS kernel image is not
  available offline.

**Open (narrowed):** either (a) runtime RouterOS FDT/kernel presents or
aliases `qcom,ipq4019`, so the QCOM sequence below executes, or (b) the
standard check is false and the generic reset plus later port-enable/EEPROM
path alone produces the observed link. Existing working-link evidence does not
distinguish (a) from (b). The earlier "derived high" conclusion was too
strong; resolving this needs live RouterOS FDT/kernel inspection or register
comparison (section 6).

Assuming the QCOM/IPQ4019 branch (our board: port flags 0 and 2, neither has
RGMII bit 0x10, so `global+0x2c` becomes 1 and the RGMII-only TCSR block at
`0x3dc0` is skipped):

#### 2.2.1 Package/PSGMII reset sequence — local helper `@0x1dac` (file `0x1dec`)

Called once before calibration and again on each calibration retry.

Pseudocode (all delays are RouterOS `arm_delay_ops` loops unless noted;
exact milliseconds not proven because the delay callback argument is a fixed
cycle constant):

```text
mdio_write(PHY5, 0x00, 0x005b)      # PHY5 reg0: PQSGMII control, bit6=1
mdio_write(PHY5, 0x00, 0x001b)      # bit6=0
mdio_write(PHY5, 0x00, 0x005b)      # bit6=1
poll up to 100 x (10 delay units):
    mmd_read(PHY5, devad=1, reg=0x28) & 1
delay 50 units
mdio_write(PHY5, 0x1a, 0x2230)
soc_reg_toggle(0x1812008, bit0):
    ioremap_reg(0x1812008, clear=0, set=1)
    delay 10 units
    ioremap_reg(0x1812008, clear=1, set=0)
msleep_interruptible(200)
# hcfg(23) == "lhgb-dk" extra switch writes skipped for d23-dk
poll up to 100 x (10 delay units):
    readl(PSGMII_BASE + 0xa0) & 1       # PSGMII_BASE = ioremap(0x98000, 0x800)
delay 50 units
mdio_write(PHY5, 0x1a, 0x3230)
mdio_write(PHY5, 0x00, 0x005f)
delay 200 units
```

`ioremap_reg(addr, clear_mask, set_mask)` is `switch.ko:ioremap_reg @0x1e28`:
read 32 bits, write `(old & ~clear_mask) | set_mask` if changed.

#### 2.2.2 Global/MMD7 setup and per-PHY calibration — `@0x3e60..0x4434`

| Step | Target | Register / action | Value | Citation |
| --- | --- | --- | --- | --- |
| 1 | PHY4 | C22 write reg `0x1f` (chip config) | `0x8500` | `@0x3e6c..0x3e80` |
| 2 | PHY0..4 | MMD7 write reg `0x8028` | `0x801f` | `@0x3e84..0x3ea4` |
| 3 | PHY31 global | C22 reg0 write | `0x1840` | `@0x3ea8..0x3eb8` |
| 4 | PHY31 global | MMD7 write `0x8021` | `0x3000` | `@0x3ebc..0x3ed0` |
| 5 | PHY31 global | MMD7 write `0x8062` | `0x05e0` | `@0x3ed4..0x3ee4` |
| 6 | PHY31 global | C22 write reg `0x10` | `0x6800` | `@0x3ee8..0x3ef8` |

Then an outer loop (counter initialized to 100 at `@0x3ecc`), body
`@0x3efc..0x4288`:

1. Clear `global+0x48` (calibration failure bitmap).
2. ESS switch MMIO base `0xc000000` (`global+4`), offsets
   `0x66c + 0x0c*i` for `i=0..4`: read, OR bit 21 (`0x00200000`), write
   (`@0x3f0c..0x3f44`).
3. First per-PHY loop `i=0..4` (`@0x3f4c..0x40b0`; the loop skip test
   additionally skips the index `global+0x34 - 1`, which is never hit on this
   board because `global+0x34` is not set outside the RGMII path):
   - C22 reg0 = `0x9000` (reset + AN enable)
   - C22 reg0 = `0x4140` (loopback/1000/full pattern used for calibration)
   - poll C22 reg `0x11` bit 10 (`0x0400`) up to 100 x (10 delay units)
   - MMD7 `0x8029` = `0x0000`, then `0x0003`
   - MMD7 `0x8020` = `0xa000`
   - delay 200 units
   - indirect MMD7 read `0x802e`, `0x802d`, `0x802f`; form
     `v = val(0x802e) | (val(0x802d) << 16)`;
     calibration OK iff `v == 0x3000 && val(0x802f) == 0`;
     set/clear `global+0x48` bit `i`
   - C22 reg0 = `0x1840`
4. Broadcast check `@0x40b4..0x4114`: C22 reg0 on PHY31 =
   `0x9000`, then `0x4140`; then poll C22 reg `0x11` bit 10 on each PHY
   0..4 (up to 100 x delay); write PHY31 MMD7 `0x8029` = 0 then 3,
   MMD7 `0x8020` = `0xa000`, delay 200 units.
5. Second per-PHY loop `i=0..4` (`@0x4168..0x426c`):
   - same MMD7 `0x802e/0x802d/0x802f` read and check, updating
     `global+0x48` bit `i+8`;
   - board-dependent MMD7 writes: `450g-dk`, and `wap2r-dk` when its
     `hcfg(39)` revision string matches `"r3"` or `"r2"`, write MMD7
     `0x8074` = `0x0670` and `0x8076` = `0x0040` (`@0x4234..0x4260`); all
     other boards, including `d23-dk`, take `@0x4208 -> @0x4a04 -> @0x4254`
     and write only MMD7 `0x8076` = `0x0670`.
6. If `global+0x48 != 0`: call the package reset helper `@0x1dac` again and
   retry the calibration loop (up to 100 entries/decrements of the retry
   counter; exits when bitmap is 0 or counter reaches 0).

MMD7 field identities used by this sequence (derived from the Linux qca8k
IPQ4019 driver definitions in `drivers/net/dsa/qca/qca8k.h` and the qca807x
LED definitions in `drivers/net/phy/qcom/qca807x.c`, which match the observed
QCA8075 protocol):

| MMD7 reg | Linux name / meaning | RouterOS use |
| --- | --- | --- |
| `0x8028` | `QCA8075_MMD7_MDIO_BRDCST_WRITE`; bit15 = `..._WRITE_EN` | PHY0..4 set `0x801f` before calibration, `0x001f` after (toggles bit15; low five bits held at `0x1f`, meaning not named in the available Linux header — **open**) |
| `0x8029` | `QCA8075_MMD7_CRC_AND_PKTS_COUNT`; bit0 frame check enable, bit1 self-clear | `0`, then `3` |
| `0x8021` | `QCA8075_MMD7_PKT_GEN_PKT_NUMB` | `0x3000` packets |
| `0x8062` | `QCA8075_MMD7_PKT_GEN_PKT_SIZE` | `0x05e0` (1504 bytes) |
| `0x8020` | `QCA8075_MMD7_PKT_GEN_CTRL`; bit13 START, bit15 INPROGR | `0xa000` during test, `0` after |
| `0x802d`/`0x802e`/`0x802f` | `QCA8075_MMD7_EG_FRAME_RECV_CNT_HI`/`_LO`/`_ERR_CNT` | pass iff `(0x802d<<16)|0x802e == 0x3000` and `0x802f == 0` |
| `0x8074`/`0x8076` | `QCA807X_MMD7_LED_100N_1`/`LED_1000N_1` (LED control) | `d23-dk` writes only `0x8076=0x0670` in the second loop; not a calibration result |

Calibration-loop execution on this board:
- The loop is entirely inside the QCOM branch of `ath8327_reset` (section
  2.2.0). If that branch is taken, the initial `0x8028=0x801f` loop, the
  first per-PHY loop, broadcast PHY31 check, second per-PHY loop and post-cal
  `0x8028=0x001f` loop all execute. Both per-PHY loops iterate `i=0..4`
  (`cmp r6,#5` / `cmp r7,#5`); their skip test is
  `if i == global+0x34 - 1`, and on this board `global+0x34` stays 0 (written
  only for an RGMII-flagged port at `@0x4474`, neither port has flag bit
  `0x10`), so the effective skip index is `0xffffffff` and no PHY is skipped.
- Each `ath8327_reset` call makes up to 100 calibration attempts (counter
  `r8=100` set at `@0x3ecc`; on failure it calls helper `@0x1dac` and retries
  at `0x3efc`). The initial `0x8028=0x801f`/PHY31 setup at `@0x3e84..0x3ef8`
  is outside that retry target and runs once per reset call. Post-cal always
  runs after success or after the retry counter reaches 0.
- This is a QCA8075 packet-generator loopback self-test: BMCR `0x4140`
  selects 1000/full loopback, reg `0x11` bit10 polls link, the 0x3000-packet/
  1504-byte generator runs, and `0x802d/e/f` verify zero-error egress
  counters. The `0x8076` write on `d23-dk` is LED configuration, not the
  pass/fail criterion. If the QCOM branch is not taken, none of these loops
  run.

Post-calibration (`@0x428c..0x4434`):
- PHY31 global MMD7 writes: `0x8021=0`, `0x8029=0`, `0x8020=0`.
- Board-gated PHY5 reg `0x0b` clear (`@0x42c8..0x4338`): reads PHY5 C22 reg
  `0x0b` (helper `0x5c`, `r1=5, r2=0xb`), computes `r3 = r0 & ~0xf0` (raw
  `e3c030f0 bic r3,r0,#0xf0`), and writes PHY5 reg `0x0b` (helper `0x9c`,
  `r1=5, r2=0xb`). It runs only for boards matching `wap2r-dk`,
  `wapr-dk`, `hap-dk`, `lhgb52-dk` or `d24-dk`: the first four match with
  `bne 0x4318` (`@0x42d4/42e4/42f4/4304`); for `d24-dk` (`@0x4308..0x4314`)
  a match leaves `r0=1` so `beq 0x433c` is not taken and it falls into
  `0x4318`, while a non-match leaves `r0=0` and `beq 0x433c` skips it.
  **For `d23-dk` every check returns 0, `beq 0x433c` is taken, and RouterOS
  does not write PHY5 reg `0x0b` at all on this board.**
- `d23-dk` block (`@0x433c..0x43a8`): for PHY0..4:
  - C22 read reg `0x14`, clear bit 5 (`0x0020`), write;
  - C22 read reg `0x00`, clear bit 15 (`& 0x7fff`), write.
- PHY31 global: C22 reg `0x10` = `0x6860`, C22 reg0 = `0x9040`
  (`@0x43ac..0x43d8`).
- For `i=0..4`: clear bit 21 of ESS MMIO `0x66c + 0xc*i`, then MMD7 write
  `0x8028 = 0x001f` on PHY `i` (`@0x43dc..0x4430`).

##### PHY5 reg `0x0b` and `qcom,tx-drive-strength-milliwatt` provenance

- The flash vendor `dtb_config.dts` has only bare `ethernet-phy@0..4` nodes
  under `mdio@90000`; it contains no `qca807x` package node and no
  `qcom,tx-drive-strength-milliwatt` property.
- The property `<300>` used by the OpenWrt DTB comes from the inherited
  upstream `qcom-ipq4019.dtsi` package node (`ethernet-phy-package@0`, whose
  compatible the board patch changes to `qcom,qca8072-package` while keeping
  `qcom,tx-drive-strength-milliwatt = <300>`).
- Linux `qca807x` maps 300 to `PQSGMII_TX_DRIVER_300MV` = `0x8` and writes
  `PQSGMII_DRIVE_CONTROL_1` (PHY5 C22 reg `0x0b`) bits 7:4 (`GENMASK(7,4)`)
  to field value `0x8`, i.e. register mask `0x80`; with low nibble `0xa`
  this is the observed OpenWrt value `0x008a`.
- No extracted RouterOS module contains the string
  `qcom,tx-drive-strength-milliwatt`; RouterOS ignores that DT property. On
  `d23-dk` RouterOS also skips the board-gated PHY5 reg `0x0b` write above,
  so it neither programs nor clears the TX-drive field on this board. The
  RouterOS final value depends on PHY5 reset/strap defaults and is **open**
  offline. On the five other named boards the branch preserves bits
  0..3/8..15 and clears bits 7:4.

#### 2.2.3 Switch-level and per-port register state relevant to SFP — verified

- In the common switch initialization block (`@0x44b4..0x4654`), if
  `global+0x2c != 0`:
  - PSGMII MMIO `0x98000 + 0x1b4` = `0x2200`;
  - PSGMII MMIO `0x98000 + 0x288` = `0x8380` for `d23-dk`
    (`@0x4a10..0x4a20 -> @0x4644`); boards matching `wap2r-dk`, `wapr-dk`,
    `hap-dk`, `lhgb52-dk` or `d24-dk` take `@0x4634` and get `0x8580`
    (`@0x45e4..0x4644`; at `@0x4630` only a non-match, including `d23-dk`,
    takes `beq 0x4a10`).
- Per-port setup loop `@0x4438..0x44a4` (run earlier, after the QCOM
  compatibility test and before the QCOM PHY/package sequence):
  - sets `port->phy.addr = base(0) - 1 + switch_port_number` -> 3 (`ether1`)
    and 4 (`sfp1`);
  - clears/sets `global+0x2c` and RGMII state; for our non-RGMII ports sets
    `global+0x2c = 1`.
- Common per-port loop `@0x4e78..0x4f70` (for each non-RGMII port, including
  PHY4/PHY3):
  - switch revision (`ath8327_read(sw, 0)`) determines the branch:
    - if revision == `0x1201`:
      - debug port `0x003d = 0x68a0`;
      - debug port `0x0000 = 0x02ea`;
      - C22 reg4 = `0x11e1`;
      - C22 reg0 (BMCR) = `0x0800` (power down).
    - otherwise:
      - debug `0x003d` read/modify clear bit 7 (`0x80`);
      - debug `0x800d` read/modify set bit 15 (`0x8000`);
      - debug `0x0000 = 0x02ee`;
      - MMD7 reg `0x003c = 0`; MMD7 reg `0x003e = 0`;
      - C22 reg4 = `0x11e1`;
      - C22 reg0 = `0x0800`.
  - Which switch revision is present on this board is **open** (both paths
    documented; `ath8327_debug` identifies `0x1201` as v1.0, `0x1202` v1.1,
    `0x1204` Rev B, `0x1302` QCA8337, `0x1700` QCA8386).

After reset, `phy_setup` runs `ath8327_init` -> `phy_atheros_init` ->
`phy_default_init`:
- `phy_default_set_adv(phy, 1000, 0, 0)` fills cached settings/link-mode masks
  for 10/100/1000BASE-T (uses mask `0x2ff` when `phy+0x14` bit 2 is set; this
  was set by the switch core for the QCA8072 type);
- `phy_default_disable` writes C22 reg0 = `0x0800` (power down).
- `ath8327_init` (`@0x52e4`) calls the base init first, then for SFP port
  flags bit 1 sets `phy+0x6c |= 0x200`.

### 2.3 Port enable / disable — verified

`ath8327_enable` (`@0x157c`) if port flags (`port+0x680`) bit 1 (SFP) is set:

```text
if board descriptor pointer == NULL: return
gpiod_set_raw_value_cansleep(gpio27, board[0x18])   # raw 1 for d23-dk
phy_cl22_wr(phy4, 0x1f, 0x0503)                     # QCA8072 chip config
call next enable in ops chain:
  phy_atheros_enable(phy):
    phy_default_enable(phy):
      phy_cl22_reset(phy):                          # @phy_helper:0x348
        reg0 = (reg0 & ~0x0800) | 0x8000            # clear power-down, set reset
        write C22 reg0; poll bit15 self-clear (up to 1000 x delay)
      phy_cl22_wr(phy, 0, 0x1200)                   # AN enable + restart AN
    id = (read reg2 << 16) | read reg3
    if id in {0x004dd0b0..0x004dd0b2} or other QCA807x bitmap entries:
      MMD3 write reg 0x805d = 0x1000                # via regs 0x0d/0x0e
      MMD7 write reg 0x003c = 0x0000
    if phy+0x138 == 9 or 10:
      debug reg 0x00 |= 0x8000
    if (phy+0x138 & ~2) == 9:                        # 9 or 11
      debug reg 0x05 |= 0x0100
```

Notes:
- For QCA8072 ID `0x004dd0b2`, the QCA807x range test at
  `phy_atheros_enable @0x3534..0x3614` (file `0x38e0`) is verified; both EEE
  disable writes execute.
- The optional interface-mode debug writes are keyed on `phy+0x138`; that
  value comes from port/DT interface data and is 0 in the `port_map` path
  (no interface property supplied), so they are not expected for this board
  (**derived**).
- `ath8327_enable` if port flags bit 1 is **not** set (e.g. `ether1` absent
  SFP): it skips TX-disable/reg31 and simply calls the next enable in the ops
  chain (`phy_atheros_enable`).

`ath8327_disable` (`@0x22bc`), SFP port:
- `gpiod_set_raw_value_cansleep(gpio27, board[0x18] ^ 1)` -> raw 0;
- then calls next disable = `phy_default_disable` -> C22 reg0 = `0x0800`
  (power down).
The generic `phy_disable` wrapper additionally clears the enabled flag,
resets cached settings, clears EEPROM-valid flag bit 5, wipes the cached
EEPROM buffer, resets `phy+0x244`, and calls `netif_carrier_off`.

**TX-disable polarity discrepancy (open):** `d23-dk` board[0x18] = 1, so
RouterOS drives GPIO27 raw 0 at start/disable and raw 1 while the port is
enabled, using the legacy integer-GPIO API (`gpiod_direction_output_raw` /
`gpiod_set_raw_value_cansleep`, not DT polarity). The existing hardware spec
describes GPIO27 as active-high TX-disable with vendor initial low; the
binary shows raw high while traffic passes, so either the cage inverts this
line, the label is misleading, or the module ignores TX_DISABLE. Needs a
hardware measurement (section 6).

#### PHY4 C22 reg `0x1f` writers — exhaustive raw-instruction check

There are exactly three code sites in the reachable `ath8327`/`phy_helper`
ops chain that write PHY4 reg `0x1f`:

1. **Reset full write** (`ath8327_reset @0x3e6c..0x3e80`):
   `3e6c e5941028 ldr r1,[r4,#0x28]` (global phy-base field),
   `3e74 e3a03c85 mov r3,#0x8500`, `3e78 e2811004 add r1,r1,#4`,
   `3e7c e3a0201f mov r2,#0x1f`, `3e80 ebfff085 bl 0x9c` (direct C22 write
   wrapper). `global+0x28` is set to `0x18` only when `hcfg(23)` matches
   `"450g-dk"` (`@0x3d24..0x3d44`); for `d23-dk` it remains BSS 0, so the
   target is MDIO address 4. Wrapper `0x9c` -> `0x38` -> `sw+0x3c` callback
   performs `mdio_write(4, 0x1f, 0x8500)`: a full overwrite, not RMW.
   `0x8500` = bit15=1 (copper page), bits10 and 8 set, mode bits 0, bits
   4/5=0.
2. **Enable full write** (`ath8327_enable @0x15c0..0x15cc`):
   `15c0 e1a00004 mov r0,r4`, `15c4 e3002503 movw r2,#0x503`,
   `15c8 e3a0101f mov r1,#0x1f`, `15cc ebfffffe bl phy_cl22_wr`
   (R_ARM_CALL relocation to `phy_cl22_wr`). `r4` is the `sfp1` `struct phy`;
   its address `phy+4` is set to 4 by the reset per-port loop
   (`@0x4438..0x444c`: `base(0)-1+5`). `phy_cl22_wr @0x260` invokes the
   `phy->mdio_write` callback (`phy+0x20`) with `(addr=4, reg=0x1f,
   val=0x0503)`: full overwrite, not RMW. `0x0503` = bit15=0 (fiber page),
   bits10/8 set, mode bits=3, bits4/5=0.
3. **Insertion RMW of bit8 only** (`ath8327_get_settings @0x5110..0x5120`):
   on the module-insertion edge after valid EEPROM, calls
   `phy_cl22_mod(phy, 0x1f, clear=0x100, set=0x100 or 0)`; raw
   `5110 e3a03c01 mov r3,#0x100`, `5118 e3a02c01 mov r2,#0x100`,
   `511c e3a0101f mov r1,#0x1f`, `5120 ebfffffe bl phy_cl22_mod`. For
   OTSFP-TX (`check_1000T_not_SP7041E` = 1) it takes `r3=0x100` (set bit8);
   only when that check is 0 and `fx` is true does it take `r3=0` (clear
   bit8). `phy_cl22_mod @0x318` does `(old & ~0x100) | set` and preserves
   every other reg31 bit. The same block then checks BMCR bit12 and ORs
   `0x1200` (`phy_cl22_set`) if set.
- No other reachable code writes PHY4 reg `0x1f`: `phy_default_set_settings`
  writes only regs 4/9/0; `ath8327_set_settings`/`ath8327_link_changed` do not
  touch reg31; the common per-port block writes reg4, BMCR0, debug registers
  and MMD7 `0x3c`/`0x3e` only. Other `mov r1,#0x1f` sites in
  `ath8327_reset` target broadcast PHY address 31, not register `0x1f`.
- Compared with OpenWrt's observed `0x0533`: `0x0533 ^ 0x0503 = 0x0030`, i.e.
  OpenWrt has bits 4 and 5 set while both RouterOS writes (`0x8500` and
  `0x0503`) clear them. RouterOS additionally starts on the copper page
  (bit15=1) in reset and switches to the fiber page (bit15=0) at enable.

### 2.4 Settings write (`set_settings`) and status read (`get_settings`)

#### `ath8327_set_settings` — verified

`ath8327_set_settings` (`@0x253c`, file `0x257c`):
- board `lhgb-dk` with RGMII flag forces 1000/full settings (not us);
- if port flags bit 1 (SFP) is **not** set: calls `ath8327_enable` then the
  base `set_settings` chain;
- if port flags bit 1 (SFP) **is** set:
  - if board descriptor pointer (`global+0xc`) is NULL: uses a direct switch
    MAC register path (writes switch register `0x10` with values `0x20261320`
    / `0x202613a0` depending on speed/autoneg; not our board);
  - if board descriptor exists (our `d23-dk`): walks the ops base chain to
    `phy_default_set_settings(phy, settings)`.

`phy_default_set_settings` (`phy_helper.ko:@0x179c`, file `0x1b48`):
- calls `phy_default_set_pause`;
- if `settings[0x0f] == 1` (autoneg):
  - read C22 reg4; replace bits 5..8 from advertising bitmap bits 0..3 and
    bits 10..11 from advertising bits 13..14, preserving other bits; write
    reg4 if changed;
  - if `phy+0x14` bit 2 (1000 capable): read C22 reg9; set bit8 from
    advertising bit4 (1000 half), bit9 from advertising bit5 (1000 full),
    preserving other bits; write if changed;
  - read C22 reg0; write `(reg0 & ~0x4000) | 0x1200` (enable AN, restart AN,
    clear loopback bit14).
- else forced mode: read C22 reg0; clear bits `0x7100` and `0x40`; set bit6
  for 1000, bit13 for 100, bit8 for full duplex; write if changed.

The default advertised mask from `phy_default_set_adv` for a 1000-capable PHY
is legacy mask `0x2ff` = 10/100/1000BASE-T half/full + autoneg + TP + MII
(the RouterOS monitor confirms advertising all 10/100/1000 baseT modes).

#### `ath8327_get_settings` — verified/derived

`ath8327_get_settings` (`@0x4f74`, file `0x4fb4`) receives `r0=phy`, `r1=settings`.

Non-SFP path (flags bit 1 clear):
- if switch port number (`port+0x682`) is 0 or 6: report link=1, speed=1000,
  full duplex, return;
- else if board `lhgb-dk` and flags bit 4 (`0x10`) set: same forced report;
- else call base `phy_default_get_settings`.

SFP path (flags bit 1 set):
```text
settings[0x34] |= 0x40
settings[0x0d] = 3
settings[0x18] = 0                       # status flags: 1=module present,2=LOS,4=tx-fault

board = global_board_descriptor
if board == NULL:
    # switch MAC register fallback: reads switch regs 0x10/0x94/0x58,
    # writes switch reg 0x58, derives link/speed (not used on d23-dk)
    ...
else:
    mod_present_raw = gpio_get_raw(GPIO24)   # 0 = present
    rx_los_raw      = gpio_get_raw(GPIO25)   # 1 = loss of signal
    phy_default_get_settings(phy, settings)  # fills base BMSR/BMCR/AN info

    if mod_present_raw != 0:                 # module absent
        i2c_sfp_reset(priv+0x358)
        goto link_status
    settings[0x18] |= 1                      # module present

    if (phy+0x4c & 1) == 0:                  # cached status bit0: insertion edge only
        if (phy+0x13c & 0x20) == 0:          # EEPROM checksum-valid flag clear
            phy_read_eeprom(phy, phy+0x144, phy+0x144)
                # raw 256-byte path: ath8327_read_eeprom -> i2c_sfp_try_get;
                # valid CC_BASE + CC_EXT sets bit 5, otherwise mode block skipped
        if (phy+0x13c & 0x20) != 0:
            r = check_1000T_not_SP7041E(phy+0x144)
                # 1 iff EEPROM[6]&0x08 and PN[0x28..0x2f] != "SP7041-E"
            fx = ((EEPROM[6] & 0x10) != 0) || (EEPROM[0x0c] == 1)
            printk("%s: set mac mode sgmii:%u 100base-fx:%u",
                   netdev_name, r, fx)
            if r != 0:
                phy_cl22_mod(phy, 0x1f, clear=0x100, set=0x100)   # set bit8
            else if fx:
                phy_cl22_mod(phy, 0x1f, clear=0x100, set=0x000)   # clear bit8
            else:
                phy_cl22_mod(phy, 0x1f, clear=0x100, set=0x100)   # set bit8
            if phy_cl22_rd(phy, 0) & 0x1000:      # BMCR AN-enable bit set
                phy_cl22_set(phy, 0, 0x1200)      # OR 0x1200 (restart AN)

link_status:
    if (phy+0xc8 & 0x10) == 0:               # raw flag; semantics unconfirmed,
                                             # expected clear for this port
        if rx_los_raw != 0:
            settings[0x18] |= 2              # LOS
        if settings.link != 0:
            settings.link = (rx_los_raw == 0) ? 1 : 0
    if settings.link != 0:
        settings.speed = 1000
        if ((EEPROM[6] & 0x10) != 0) || (EEPROM[0x0c] == 1):
            settings.speed = 100
        settings.duplex = 1                  # full duplex
    tf = board[0x04] (tx-fault GPIO)
    if tf >= 0 and gpio_get_raw(tf) != 0:
        settings[0x18] |= 4
```

For OptTech `OTSFP-TX` EEPROM bytes (sanitized): `[6]=0x08`, `[0x0c]=0x0d`,
PN `"OTSFP-TX"`, checksum bytes valid, `[0x5c]=0x00` (no A2/DDMI read).
Therefore:
- `check_1000T_not_SP7041E` returns **1**;
- `fx` = false (`0x08 & 0x10 == 0`, byte `0x0c != 1`);
- logged line is `set mac mode sgmii:1 100base-fx:0`;
- PHY4 reg31 bit8 is set (and for this module was already `0x0503`);
- BMCR AN restart `|0x1200` is performed on insertion when BMCR bit 12 is set;
- reported link speed is always **1000/full** when QCA PHY4 link is up and
  `rx_los` is clear (under the normal `phy+0xc8 & 0x10 == 0` condition),
  irrespective of the module's copper-side speed. The speed-100 branch in the
  link status block reads cached EEPROM bytes directly, independent of the
  insertion-edge `fx` local.

`phy_default_get_settings` (`phy_helper.ko:@0xabc`, file `0xe68`) reads PHY4
through C22: BMSR reg1 (link bit2), BMCR reg0, ANAR reg4, LPA reg5, and if
`phy+0x14` bit 2 is set also reg9/reg10; derives link/speed/duplex/pause into
the caller-supplied settings buffer (the poll helper copies it into `phy+0x34`
afterward) and updates flag bit 4 of `phy+0x13c` on link-state change. It does
not access the module PHY or SFP GPIOs.

### 2.5 Polling and switch link updates — verified/derived

- `phy_helper` has a periodic poll timer `phy_poll_timer @0xf1c` (file
  `0x12c8`): `mod_timer(global_timer, jiffies + 10)` and queues work
  (`queue_work_on(4, system_wq, global_work)`).
- `phy_poll_task @0x27c4` (file `0x2b70`) walks the global phy list under
  `rtnl_lock`; per-phy countdown (`phy+0x28`, initialized to `0x14` in
  `phy_enable @0x2988`) gates calls to the local update routine at `0x245c`
  (file `0x2808`).
- The update routine calls `ath8327_get_settings` each cycle (via the ops
  chain), then compares old/new link, speed, duplex and link flags; when
  changed it invokes the link-change callback (`switch_port_link_changed` ->
  `ath8327_link_changed`), and updates cached settings.
- `phy_enable`/`phy_disable` toggle carrier (`netif_carrier_off/on`) and the
  poll timer/list state. No polling touches the SFP module's 88E1111.
- Exact poll period in milliseconds is **open** (depends on RouterOS kernel
  HZ and the per-phy countdown); the timer re-arm value is exactly 10 jiffies.

---

## 3. 88E1111 / MDIO-over-I2C analysis and module quirks

### 3.1 Does RouterOS initialize the Marvell 88E1111? — **No (verified by exhaustive static trace; derived for runtime)**

Evidence:

1. **No 88E1111 ID or driver binding.**
   - The module PHY ID `0x01410cc2` (or its halves `0x0141` / `0x0cc2`) does
     not appear as a match constant anywhere in the network modules.
   - `phy_get_ops_from_dt` (`phy_helper.ko:@0xe44`) has a four-entry
     `of_device_id` table (`.rodata+0x0..0x3d4`) matching only
     `"en8801"`, `"en8811"`, `"atheros"`, `"qca8081"`; there is no Marvell
     entry. The `ath8327` switch type supplies its own inline
     `ath8327_phy_ops` -> `phy_atheros_ops` -> `phy_default_ops`; neither
     chain contains 88E1111 logic.
   - `phy_marvel_*` / `phy_mv_*` in `phy_helper.ko` support only
     88E1545/88E1548/88E1780/88x3310/88x3540/88x3610/88E2110 families and are
     driven only through `phy_cl22_*`/`phy_cl45_*`/`phy_mmd_*` on a bound
     `struct phy` at the switch's own MDIO addresses (Marvell Prestera / other
     switch drivers import those ops; `ath8327.ko` does not). None is an
     88E1111 driver and none is reachable for the SFP port.
   - `ath8327.ko` does not call `phy_setup` for an SFP module phy; it only has
     the two board-side QCA8072 port `struct phy` objects (MDIO 3 and 4).
2. **All SFP I2C accesses are EEPROM-only at 7-bit addresses 0x50/0x51.**
   - `i2c_sfp_try_get` (`phy_helper.ko:@0x3284`, file `0x3630`) and its
     `i2c_master_recv` helper (`@0x3104`) build standard I2C messages to:
     - I2C 8-bit write address `0xA0` (7-bit 0x50 = SFP EEPROM A0), I2C byte
       offset 0, length 0x80, into cache offsets `0x00..0x7f`;
     - I2C 8-bit write address `0xA2` (7-bit 0x51 = EEPROM A2), only if
       EEPROM byte `0x5c` bit 6 is set (A2/DDMI indicator): I2C byte offset 0,
       length 0x80, into cache offsets `0x80..0xff` (the second 128-byte page).
       For `OTSFP-TX` byte `0x5c=0x00`, so A2 is not read.
   - It verifies both 7-bit sums: bytes `0x00..0x3e` vs byte `0x3f`
     (CC_BASE), and bytes `0x40..0x5e` vs byte `0x5f` (CC_EXT); on success it
     sets cache-loaded flag `i2c_sfp+0x100`. `i2c_sfp_reset` (`@0x2c08`)
     zeroes offsets `0..0xff` and clears the loaded byte; adapter number is
     stored at `+0x104` (set to 0 by `ath8327_start @0x3ab4`).
   - `i2c_master_send` helper `@0x2ff4` / `i2c_sfp_set @0x30cc` are not called
     by `ath8327.ko` (only other switch drivers import `i2c_sfp_set`); no
     write path is used for this board.
   - `ath8327_read_eeprom @0x1474` is the only EEPROM caller on this board; it
     reads offset 0, length 0x100 through `i2c_sfp_try_get` into
     `phy+0x144` when port flags bit 1 and board descriptor exist.
3. **No MDIO-over-I2C protocol.**
   - Linux's SFP management bus (`mdio-i2c`, Marvell C22 default) maps MDIO
     PHY address 22 (0x16) to I2C address `0x40 + 0x16 = 0x56` (and uses
     payload formats with register/page framing). RouterOS contains no
     `mdio-i2c` bind/registration and no I2C transaction to `0x56` anywhere in
     the network modules; the only SFP I2C addresses are 0xA0 and 0xA2.
   - `phy_helper`'s `__phy_sfp_i2c_read`/`__phy_sfp_i2c_write_byte` are part of
     the unused `phy_sfp` FSM (and also use SFP EEPROM addresses, not
     0x56/MDIO framing).
   - No page-select register writes, soft reset, or mode-register (reg27)
     accesses to any PHY at MDIO address 0x16 exist in the module set.
4. **What RouterOS does instead** — it reads the module EEPROM (section 3.2)
   solely to classify the module, and relies on the module's power-on
   strapping/default state (confirmed by the OpenWrt probe registers:
   88E1111 ID `0x01410cc2`, page 0 reg27 `0x829c`, i.e. mode 0xC
   `COPPER_1000X_NOAN`: host/serial side 1000BASE-X without serial AN, bit 15
   fiber/copper auto set; copper page BMCR `0x1140` with copper AN enabled).
   RouterOS leaves reg27, the copper/fiber pages, soft reset, and
   advertisements completely untouched.

**Caveat:** the RouterOS kernel image itself is encrypted/compressed in the
dump and only loadable network modules were disassembled. A built-in kernel
driver could in principle exist, but no device instantiation path for it is
present in the modules/FDT (no `sff,sfp`/`rb,sfp` node, no mdio-i2c
allocation, and phy_helper owns all SFP I2C transfers). Confidence: verified
at module level, derived overall.

### 3.2 EEPROM fields actually consumed — verified

| EEPROM offset | Use |
| --- | --- |
| `0x00..0x3e` | A0 image covered by CC_BASE checksum (no separate semantic use found for byte 0) |
| `0x06` | transceiver code: bit 3 (`0x08`) = 1000BASE-T; bit 4 (`0x10`) participates in `ath8327`'s 100BASE-FX heuristic |
| `0x0c` | nominal bitrate: value `1` also triggers the 100BASE-FX heuristic and forces reported speed 100 |
| `0x28..0x2f` | vendor part number, compared for 8 bytes against `"SP7041-E"` (`ath8327` local check `@0x1528`) |
| `0x3f` | CC_BASE checksum |
| `0x40..0x5e` | CC_EXT sum input |
| `0x5f` | CC_EXT checksum |
| `0x5c` bit 6 | if set, read A2 (0x51) byte offset 0..0x7f into cache `0x80..0xff` (not set for OTSFP-TX) |

### 3.3 Quirk-table applicability — verified

- `phy_helper.ko`'s SFP FSM module-quirk strings (in
  `phy_sfp_fsm_state_module_probe`: `"SP7041-E"`, `"XS+31LC10D"`,
  `"SFP-GB-GE-T"`, `"SFP-2.5G-T"`, `"SFP-10/25GSR-85"`, `"mikrotik"`,
  `"mikrotikds+85lc01d"`, `"mikrotiks+rj02"`, high-speed module names) contain
  **no OptTech / OTSFP-TX entry**. That parser is also inactive for this port
  because no `phy_sfp` object is attached via the `port_map` path.
- `ath8327.ko` has its own single string check `"SP7041-E"` at `@0x1528`. It
  is not a name-only quirk: it checks `EEPROM[6] & 0x08` (1000BASE-T code)
  and then compares PN with `"SP7041-E"`. If the PN is **not** `"SP7041-E"`,
  it returns 1, which the log calls `sgmii:1`; for OTSFP-TX this returns 1.
  `phy_default_set_adv_sfp` in `phy_helper.ko` (exported, used by the Prestera
  driver) is not referenced by `ath8327.ko` and does not apply here.
- Therefore the applicable handling is the **generic 1000BASE-T copper-SFP
  branch** in `ath8327_get_settings`, with the `SP7041-E` exclusion and the
  EEPROM 100BASE-FX heuristic described in section 2.4.

### 3.4 MMD7 `0x807e` scan — verified

RouterOS never writes MMD7 `0x807e` on PHY4/5 (or any other PHY). Across all
291 extracted RouterOS main + Wi-Fi `.ko` files there is no instruction
immediate `0x807e` and no aligned 32-bit literal/data word `0x0000807e` (nor
any string containing it). `ath8327.ko` writes only MMD7 `0x8020`, `0x8021`,
`0x8028`, `0x8029`, `0x8062` in the reset/calibration path and LED registers
`0x8074`/`0x8075`/`0x8076`/`0x8077` in LED helpers/branches;
`phy_helper.ko` writes `0x8074`–`0x8077` only in unrelated QCA8075/Atheros LED
control functions. Linux `qca807x` writes `0x807e` bit 0
(`QCA807X_MMD7_FIBER_MODE_AUTO_DETECTION_EN`) on fiber/SFP insertion; that
write is absent from RouterOS.

---

## 4. Explanation of the observed 100 Mbit/s copper operation

Facts established offline:

- **verified (runtime):** with Archer WAN forced to 100BASE-TX full only, L2
  ARP passed through `sfp1`; RouterOS `monitor` still reported `rate: 1Gbps`
  and stale partner advertisements (`docs/sfp-routeros-diagnostics.md`).
- **verified (binary):** RouterOS never touches the module 88E1111 (section
  3); QCA8072 PHY4 is the only active side. RouterOS configures PHY4 into
  combo PSGMII/fiber mode (`reg31=0x0503`, bits 8 and 10 set, page bit15=0,
  mode bits=3), enables/restarts QCA8072 autonegotiation via BMCR `0x1200`,
  and on module insertion sets reg31 bit8 and logs `set mac mode sgmii:1
  100base-fx:0` for this generic 1000BASE-T SFP. Its status path derives link
  from QCA8072 PHY4 BMSR and **forces** reported speed 1000/full unless EEPROM
  bytes indicate 100BASE-FX; it does not read the module's copper speed.
- **verified (runtime/probe):** the module 88E1111 is in default mode
  `reg27=0x829c` (mode 0xC `COPPER_1000X_NOAN`: host/serial side 1000BASE-X
  without AN, bit15 auto set) with its copper page BMCR AN enabled (`0x1140`).
- **project datasheet note (derived):** the OTSFP-TX datasheet is recorded in
  `docs/sfp-openwrt-research.md` as stating that 10/100/1000BASE-T operation
  requires a host SGMII interface and that a non-SGMII SerDes limits the module
  to 1000BASE-T. That conflicts with a simple fixed-1000BASE-X model and has
  not been reconciled with the observed 100 Mbit/s traffic.

What is established: the 100 Mbit/s copper negotiation is performed on the
module side, not by RouterOS. RouterOS never writes the module PHY, and forcing
RouterOS `sfp1 advertise=100M-baseT-full` alone did not change the Archer link,
which is consistent with the module's own copper page (`reg0=0x1140`, AN
enabled) negotiating with the partner while the QCA8072 only sees its
configured PSGMII-combo/fiber host-mode link. The RouterOS `monitor` `1Gbps`
field is not evidence that the
host SerDes actually runs at 1 Gbit/s: for the generic 1000BASE-T SFP branch the
status function overwrites the speed with `1000` whenever PHY4 reports link.

The evidence does **not** select a single mechanism for reconciling 100 Mbit/s
copper with the QCA8072 host link (**open**). Candidate mechanisms:

1. **Module-side rate adaptation:** the 88E1111 negotiates 10/100/1000 on copper
   and internally rate-matches/bridges that traffic onto its serial side, while
   the QCA8072 host link remains a 1000 Mbit/s stream (1000BASE-X-compatible or
   an SGMII-equivalent no-AN mode, depending on the undocumented QCA `reg31`
   bits). This must account for the datasheet's SGMII requirement; either the
   module has undocumented rate adaptation in mode 0xC, or the host mode is
   SGMII-compatible despite the qca807x naming.
2. **Host-side 100BASE-FX/other mode:** the QCA8072 combo port actually runs a
   100 Mbit/s or rate-adapted host mode for this module (for example
   100BASE-FX), the module converts between 100BASE-TX copper and that serial
   mode, and RouterOS still reports 1 Gbps solely because its status code
   forces the speed field. QCA8072 PHY4 BMSR link-up alone cannot distinguish
   1000BASE-X from 100BASE-FX in this path.
3. **Vendor SerDes mode in `reg31` bits 4/5/8/10:** these bits are undocumented
   in upstream `qca807x` (which knows only mode 3 = PSGMII combo fiber for
   1000BASE-X/100BASE-FX and bit15 page select). RouterOS's values
   (`0x8500` at reset, `0x0503` at enable, including clearing bits 4/5) may
   select a host SerDes behavior that interoperates with the 88E1111's power-on
   mode; a hardware capture of QCA PHY4 status and the module pages is needed
   to decide.

Static analysis rules out any RouterOS I2C or MDIO access to the module to
switch its copper/serial mode; whatever happens is module-internal or a
consequence of the QCA SerDes mode. Separating mechanisms 1–3 is the purpose
of experiment 4 in section 6.2.

---

## 5. OpenWrt fallback differences and clean-room requirements

### 5.1 What the OpenWrt fallback test did vs RouterOS

OpenWrt 6.18.68 with the test-only `qca807x` SGMII acceptance fallback
(`docs/sfp-openwrt-research.md`):
- stock rejected SGMII-selected module; fallback configured the combo port for
  Mode 3 PSGMII combo + fiber page, set MMD7 `0x807e` bit 0 fiber
  auto-detection, and set `PORT_FIBRE`;
- observed QCA8072 PHY4: `reg31=0x0533` (mode 3, fiber page, bits 8 and 10
  set, **bits 4 and 5 also set**), `reg0=0x1140`, `reg1=0x61c9` (no link),
  `reg4=0x01e0`, `reg26=0x0001` (no media-detect bit), `reg5=0`, MMD7
  `0x807e=0x0009`, MMD3 `0x805a=0x3000`;
- package PHY5: `reg0=0x005f`, `reg11=0x008a`, MMD1 `0x6d=0x220c`;
- module 88E1111 detected over MDIO-over-I2C but unbound (`CONFIG_MARVELL_PHY`
  disabled); module registers stayed default (`reg27=0x829c`);
- `sfp1` remained NO-CARRIER; Archer port 1 stayed down.

Concrete behavioural differences vs RouterOS:

| Area | RouterOS | OpenWrt fallback |
| --- | --- | --- |
| PHY4 `reg31` | reset writes `0x8500`, enable writes `0x0503` (bits 4/5 clear) | leaves strap bits 4/5 set -> `0x0533` |
| Package/PSGMII reset/calibration | if QCOM branch taken: full `@0x1dac` sequence (PHY5 reg0 `0x5b/0x1b/0x5b`, PHY5 `reg0x1a=0x2230` then `0x3230`, MMD1 `0x28` poll, SoC `0x1812008` bit0 toggle, `msleep_interruptible(200)`, PSGMII `0xa0` poll, final PHY5 reg0 `0x5f`), PSGMII MMIO `0x288=0x8380`, plus up to 100-attempt per-PHY packet-loopback calibration with MMD7 `0x8028=0x801f→0x001f`, `0x8021`, `0x8062`, `0x8029`, `0x8020`, `0x802d/e/f` and BMCR `0x9000/0x4140/0x1840` | only Linux qca807x package init (mode/PSGMII reset toggle/analog control/0x805a), no RouterOS calibration/0x1a/0x28/PSGMII MMIO `0x1b4/0x288` writes |
| PHY5 reg `0x0b` / TX-drive | **no write on d23-dk** (clear-bits-`f0` branch is board-gated to five other models); ignores `qcom,tx-drive-strength-milliwatt` | Linux qca807x maps inherited DTB property `<300>` to bits7:4=`0x8` (register `0x80`), observed `0x008a` (low nibble `0xa`) |
| Per-port/board tuning | d23-dk: clear PHY0..4 reg0x14 bit5 and BMCR bit15; debug-port writes; PHY31 broadcast setup; reg4 `0x11e1`; reset leaves BMCR `0x0800` until port open | generic Linux config (`reg4=0x01e0`, BMCR `0x1140` observed) |
| Mode-select / EEPROM | reads EEPROM 0x50; selects `sgmii/100base-fx` from EEPROM bytes 6/0x0c/PN; for OTSFP-TX logs `sgmii:1,100base-fx:0`, sets reg31 bit8, restarts AN | does not read EEPROM for host-mode selection; relies on SFP core `SGMII` selection and forces 1000BASE-X fallback |
| Fiber auto-detect | never writes MMD7 `0x807e` anywhere; MMD7 `0x8028` broadcast write enable set `0x801f` then disabled `0x001f` | sets MMD7 `0x807e=0x0009` (bit0=1) |
| EEE/link enable | port enable clears power-down/reset, BMCR `0x1200`, disables EEE MMD3 `0x805d=0x1000` and MMD7 `0x003c=0`; get path restarts AN once on insertion | Linux genphy settings (`reg0=0x1140` observed), no RouterOS EEE disable/restart sequence |
| TX-disable | raw GPIO27 0 at start, 1 on enable, 0 on disable | `tx_disable: 0` state; DTS assumed active-high |
| Module PHY | never configured (88E1111 left default) | also left unbound/unconfigured |
| Link status | derived from QCA8072 PHY4 BMSR, cleared on `rx_los` (normal flag state); module presence is a separate status bit; forced speed 1000 (or 100 for 100FX hint) | Linux phylink/SFP/fiber status; link down observed |

Because OpenWrt observed PHY4 `reg1=0x61c9` (link down) while the module
copper side was also not linkable, static analysis cannot isolate which single
difference blocked OpenWrt. Missing package/PSGMII calibration/reset and
PSGMII `0x288=0x8380`, wrong reg31 bits 4/5, missing AN restart/EEE/Wake
sequence, and MMD7 `0x807e` auto-detect are candidate causes. Whether the
RouterOS QCOM branch executes at all (section 2.2.0) and whether OpenWrt's
DT-driven PHY5 reg `0x0b = 0x8a` differs from the RouterOS
power-on/default value (RouterOS does not write reg `0x0b` on d23-dk) are
also open. The module's 88E1111 not coming up on copper while host SerDes is
down (some SFPs gate copper link on SerDes sync) is plausible and must be
checked (section 6).

### 5.2 Clean-room implementation requirements

These are behavioural requirements derived from the evidence, not vendor code.
Any independent implementation must satisfy them (or prove a simpler subset
sufficient by hardware test). Confidence is given per item.

**R1 — Port/PHY topology and bindings (verified)**
- `sfp1` is QCA8072 combo port routed through switch MAC port 5, PHY MDIO
  address 4; `ether1` is PHY MDIO address 3; package control/PSGMII PHY is
  MDIO address 5. The SFP cage is GPIO-controlled with I2C EEPROM at adapter 0,
  7-bit addresses 0x50/0x51; `mod-def0` = GPIO24 active-low, `rx_los` = GPIO25
  active-high, no `tx_fault`, `tx_disable` = GPIO27. Module-detect/LOS are
  polled, not interrupt-driven.
- Do **not** require the module 88E1111 to be bound/configured for operation;
  RouterOS proves the module's power-on state (`reg27=0x829c`, mode 0xC,
  copper AN enabled) works. If a Linux Marvell PHY driver is bound, ensure its
  configured interface mode matches the QCA host mode; do not silently switch
  the module to SGMII while driving QCA8072 as 1000BASE-X (open which mode
  Linux should use).

**R2 — Host-side mode selection (derived, high)**
- For a copper 1000BASE-T SFP (SFF-8472 EEPROM byte 6 bit 3 set, or Linux SFP
  core selecting SGMII/1000BASE-T), the QCA8072 combo port must be driven in
  PSGMII-combo/fiber-page mode with `reg31` mode bits 3 (value 3) and bit 15
  cleared, i.e. RouterOS final `0x0503` (`0x0400|0x0100|0x0003`). The strap
  bits 4 and 5 present in OpenWrt's `0x0533` must be cleared (RouterOS writes
  `0x8500` at init and `0x0503` at enable; whether clearing is critical is
  open, but it is the observed working value).
- Generic 1000BASE-T copper module quirk selection: let
  `r = (EEPROM[6] & 0x08) && PN != "SP7041-E"` and
  `fx = (EEPROM[6] & 0x10) || EEPROM[0x0c] == 1`. RouterOS sets reg31 bit8
  when `r != 0`; when `r == 0` it clears bit8 only if `fx`, otherwise sets it.
  Reported speed is 100 whenever `fx` is true and the link is up (independent
  of `r`). For OTSFP-TX `r=1`, `fx=0`, so bit8 is set and logged as
  `sgmii:1`. Unknown modules end with bit8 set. Do not apply the unused
  `phy_helper` SFP-FSM high-speed/name quirk tables to this port.
- RouterOS never writes MMD7 `0x807e` (section 3.4; the constant is absent
  from all RouterOS modules); implementers must test whether leaving it clear
  (RouterOS) or setting bit 0 (Linux qca807x) is required for the copper
  module.

**R3 — QCA8072 package/SerDes initialization (derived, exact values verified)**
- The package control PHY5 and PSGMII/SerDes path must be initialized at boot
  with the RouterOS sequence in section 2.2.1/2.2.2 or a hardware-proven
  subset. At minimum the implementation must account for:
  - PHY5 `reg0` pulse sequence (`0x5b -> 0x1b -> 0x5b`, final `0x5f`) and
    PHY5 `reg0x1a` values `0x2230`/`0x3230`, MMD1 `0x28` bit0 poll;
  - SoC reset bit `0x1812008` bit0 set/clear and 200 ms sleep;
  - PSGMII MMIO registers `0x98000+0x1b4=0x2200` and
    `0x98000+0x288=0x8380` for d23-dk (the `0x8580` value is for the other
    five named boards);
  - PHY5 C22 reg `0x0b` is **not** written on d23-dk (the clear-bits-`f0`
    branch is skipped); Linux qca807x's `0x008a` from inherited DTB `<300>`
    should be compared against the RouterOS default on hardware before
    treating it as required;
  - per-PHY calibration/MMD7 updates (`0x8028` `0x801f`→`0x001f`, `0x8021`,
    `0x8062`, `0x8029` 0/3, `0x8020=0xa000`, reads `0x802d/e/f == 0x3000/0`,
    `0x8076=0x0670` on d23-dk) with retry if the bitmap is non-zero;
  - PHY4/global BMCR sequence (`0x1840`, `0x9000`, `0x4140`, `0x1840`,
    `0x0800`, `0x1200`) and debug-port writes (revision-dependent).
  Because these are many hardware-specific calibration writes, they are
  candidates, not all individually proven necessary; see section 6 for the
  minimum hardware discrimination test.

**R4 — Port enable/disable and EEE (derived, high)**
- On SFP port enable: write PHY4 reg31 `0x0503`, perform QCA PHY reset/wake
  (clear power-down bit 11, set reset bit 15, poll, then BMCR `0x1200`), and
  disable EEE with standard indirect MMD writes: MMD3 reg `0x805d = 0x1000`
  and MMD7 reg `0x003c = 0x0000` (QCA8072 ID in the QCA807x range).
- On port disable: power down PHY4 with BMCR `0x0800`, clear cached
  EEPROM-valid state, and set TX_DISABLE inactive. Resolve TX_DISABLE physical
  polarity by test (RouterOS raw 1 while enabled).

**R5 — EEPROM/status/link handling (verified/derived)**
- Read SFP A0 EEPROM through I2C 0x50 (byte offset 0, 0x80 bytes into
  logical offsets 0..0x7f); optionally read A2 at I2C 0x51 (byte offset 0,
  0x80 bytes into logical offsets 0x80..0xff) if byte `0x5c` bit 6 is set.
  Validate CC_BASE/CC_EXT. Do not perform MDIO-over-I2C access to 0x56 for
  basic copper operation.
- On module insertion transition (presence GPIO24 goes active): once, after
  EEPROM validation, choose reg31 bit8 / AN restart per R2 and log/record the
  classification; RouterOS's insertion-edge guard is cached status bit 0
  (`phy+0x4c`). If EEPROM bit5 remains set, reinsertion without a port disable
  reuses the cached image; on removal RouterOS resets only the i2c helper cache,
  while port disable clears the EEPROM-valid bit and buffer.
- Link status = QCA8072 PHY4 BMSR link, cleared when `rx_los` is active (under
  the normal `phy+0xc8` bit 4 clear condition); module presence (GPIO24 raw 0)
  is reported as a separate status flag and is not ANDed into the link result
  in `ath8327_get_settings`. tx-fault is absent on this board. Report full
  duplex and speed 1000 for a generic 1000BASE-T copper module (or 100 for the
  EEPROM 100BASE-FX hint), regardless of module copper-side negotiated speed.
- RouterOS leaves the host QCA8072 mode in the generic 1000BASE-T SFP state
  and does not explicitly program a copper-speed-dependent SerDes mode; do not
  configure the module PHY for forced 100 Mbit/s. Whether the host QCA link
  actually runs at 1000 or another rate during 100 Mbit/s copper operation is
  open (section 4).

**R6 — Polling/link propagation (verified)**
- Poll PHY4/package status periodically (RouterOS uses a 10-jiffy timer,
  `phy_poll_timer`) and update switch MAC port link/speed state on change;
  poll GPIO24/25 and EEPROM presence; no SFP interrupt handler.

---

## 6. Unproven offline and minimal hardware experiments

### 6.1 Open questions

1. **Live RouterOS FDT compatibility / reset branch [open — narrowed]**:
   binary check is definitively `of_machine_is_compatible("qcom,ipq4019")`
   (relocation/bytes verified, section 2.2). Dumped flash `dtb_config` root
   compatible lacks it, and no module supplies the skipped QCA807x package
   init. Determine whether runtime RouterOS modifies/presents the compatible
   string or has a patched `of_machine_is_compatible` (so QCOM sequence runs),
   or whether generic branch + port enable/EEPROM path suffices. Read
   `/proc/device-tree/compatible` and PHY/PSGMII register state on RouterOS if
   access exists; PSGMII `0x288=0x8380` and MMD7 `0x8028` writes occur only in
   the QCOM branch.
2. **QCA807x reg31 bit semantics [open]**: exact meaning of bits 4, 5, 8, 10
   and whether bit8 selects SGMII or 1000BASE-X; whether bit8 is already 1
   from hardware strap (OpenWrt observed `0x0533`) and RouterOS mainly clears
   bits 4/5. Confirmed binary writers are full writes `0x8500`/`0x0503` plus
   insertion RMW of bit8 only (section 2.3); bits 4/5 are the exact `0x30`
   difference from OpenWrt `0x0533`. Also whether PHY4 BMCR soft reset
   preserves reg31 mode/page.
3. **Necessity of package calibration [open]**: which of the RouterOS PHY5 /
   PSGMII MMIO / MMD7 packet-generator calibration / debug writes (including
   PSGMII `0x288=0x8380`, `0x8028` broadcast-enable sequence) are required
   for link vs merely conservative vendor tuning. All of them are inside the
   QCOM branch.
4. **100 Mbit/s host/module mechanism [open]**: determine whether the QCA8072
   host link actually stays at 1 Gbit/s (module-side rate adaptation) or runs
   at 100 Mbit/s/100BASE-FX/another rate-adapted mode, and which QCA `reg31`
   bits/mode make the 88E1111 (mode 0xC) link at all. The RouterOS monitor
   `1Gbps` field is forced by software and cannot distinguish these.
5. **TX_DISABLE polarity [open]**: RouterOS raw 1 while enabled vs OpenWrt DTS
   `GPIO_ACTIVE_HIGH`; verify physical level and whether the cage/module
   observes it.
6. **Switch revision branch [open]**: which debug/BMCR branch (revision
   `0x1201` or other) runs on this board.
7. **Per-phy poll period / timing [open]**: exact HZ-dependent interval and
   whether interface down/up clears EEPROM cache as assumed.
8. **`phy+0xc8` bit 4 [open]**: what capability/mode flag this raw bit means,
   its value on this port, and whether it ever suppresses `rx_los` gating.
9. **PHY5 reg `0x0b` default vs OpenWrt `0x008a` [open]**: RouterOS does not
   write PHY5 reg `0x0b` on `d23-dk` and ignores
   `qcom,tx-drive-strength-milliwatt`; Linux qca807x writes bits7:4=`0x8`
   from the inherited `<300>` property. Read PHY5 reg `0x0b` on the hardware
   under RouterOS to see whether the power-on/default matches `0x008a`.
10. **MMD7 `0x8028` low bits [open]**: bit15 is the documented MDIO broadcast
    write enable; the semantics of the low `0x1f` bits held by RouterOS are
    not named in the available Linux header.

### 6.2 Minimal hardware experiments on OpenWrt (with recovery armed)

Use a dead-man reboot (hardware watchdog or scheduled watchdog as in
`docs/sfp-openwrt-research.md`) for every PHY/package register experiment; do
not clear PHY5 `reg0` bit 6 at runtime without one (earlier test dropped the
PSGMII link and required a power cycle).

1. **Host-side bisection without touching PHY5** (low risk):
   with Linux qca807x fallback and module inserted, compare in small steps:
   (a) set PHY4 reg31 `0x0503` (clear bits 4/5) and verify readback;
   (b) clear/set MMD7 `0x807e` bit0;
   (c) write BMCR `0x1200` and restart AN, read BMCR/BMSR/reg26/reg31;
   (d) disable EEE via MMD3 `0x805d=0x1000`, MMD7 `0x3c=0`;
   (e) read module 88E1111 copper reg1/BMCR/advert and Archer link state
   after each step. This isolates whether the QCA PHY4 side alone is blocking
   link.
2. **Package/PSGMII sequence test** (boot-time only, dead-man armed): add
   RouterOS sequence from section 2.2.1/2.2.2 to a test image's qca807x
   package init (or early boot script before interfaces) and check PHY4
   link/reg26 and Archer port. Bisect: first PHY5 reset/0x1a and PSGMII MMIO
   writes (`0x1b4=0x2200`, `0x288=0x8380`), then per-PHY packet calibration
   (`MMD7 0x8028/0x8021/0x8020/0x8029/0x8062` and `0x802d/e/f`), then
   debug/board tweaks. Keep PHY5 reg `0x0b` separate: read its default and
   compare with Linux qca807x's DT-driven `0x008a`; RouterOS's clear-bits-`f0`
   branch is skipped on `d23-dk`, so do not include it as a RouterOS d23 step.
3. **Module 88E1111 control test**:
   - keep `CONFIG_MARVELL_PHY` disabled/unbound and verify whether host fix
     alone makes Archer copper link up (proves module defaults sufficient);
   - separately enable `kmod-phy-marvell`, read module page 0/reg27 before and
     after probe; verify whether the generic driver switches it to SGMII and
     whether that helps or breaks link;
   - test a manual 88E1111 reg27 SGMII mode vs 1000BASE-X mode only against
     the actual QCA host setting, to determine which host/line mode links.
4. **100 Mbit/s mechanism test on a working OpenWrt link**:
   force Archer WAN to 100BASE-TX full only (procedure in diagnostics doc),
   verify ARP/L2 traffic, then measure rather than infer the host side: read
   QCA8072 PHY4 BMSR (`reg1`), media-select/status (`reg26`), module copper and
   fiber pages, and if possible determine the actual QCA serial rate/media
   (1000BASE-X vs 100BASE-FX/SGMII-like). Repeat at 1 Gbit/s and with a known
   1000BASE-X fiber module/loopback. Do not use the RouterOS `1Gbps` monitor
   field as evidence; it is software-forced. If QCA PHY4 reports a 100 Mbit/s
   media-link mode, mechanism 2 (host-side 100M) is active; if it reports
   1000BASE-X while copper is 100M, mechanism 1 or a vendor host mode is
   active.
5. **TX-disable polarity test**: compare GPIO27 electrical level under
   RouterOS-equivalent states and under OpenWrt active-high vs active-low
   configuration; check module presence/EEPROM and copper link with each.
6. **Fiber 1000BASE-X validation** (independent of copper module): insert a
   known 1000BASE-X fiber SFP with optical loopback, test RouterOS-style
   `reg31=0x0503` vs OpenWrt `0x0533` and MMD7 `0x807e` off/on; this
   validates the QCA8072 combo SerDes path separately from the copper module.
7. **RouterOS live capture (read-only) if ever available**: read running
   `/proc/device-tree/compatible`, switch revision register 0, PHY4/PHY5
   registers (including PHY5 reg0x0b and `phy+0xc8` if accessible), PSGMII
   MMIO `0x1b4/0x288`, GPIO27 raw level, and module 88E1111 registers under
   RouterOS to resolve items 1–10 without inference.

---

## 7. Summary — key register sequence and OpenWrt requirements

**RouterOS working sequence for the OTSFP-TX on this board (condensed;
QCOM-branch sequence conditional on section 2.2.0):**

1. Port map: switch port 5 / PHY addr 4 = `sfp1` (flags SFP), switch port 4 /
   PHY addr 3 = `ether1`; SFP GPIOs 27/24/25 and i2c-gpio adapter 0
   (SDA35/SCL34); port PHY ops chain `ath8327_phy_ops -> phy_atheros_ops ->
   phy_default_ops`; no phy_sfp FSM attached.
2. Boot/reset (`ath8327_reset`, `qcom,ipq4019` branch):
   - PHY5 package/PSGMII: reg0 `0x5b -> 0x1b -> 0x5b`; poll MMD1 `0x28` bit0;
     delay; PHY5 `reg0x1a=0x2230`; set `0x1812008` bit0, delay, clear it;
     `msleep_interruptible(200)`; poll PSGMII `0xa0` bit0; delay; PHY5
     `reg0x1a=0x3230`; reg0=`0x5f`; delay.
   - PHY4 reg31=`0x8500`; MMD7 `0x8028=0x801f` on PHY0..4; PHY31 broadcast
     (`reg0=0x1840`, MMD7 `0x8021=0x3000`, `0x8062=0x05e0`,
     `reg0x10=0x6800`); per-PHY packet-loopback calibration/retries
     (`0x9000/0x4140`, reg `0x11` bit10, MMD7
     `0x8029/0x8020/0x802d/e/f`, `0x8076=0x0670` on d23-dk, BMCR `0x1840`);
     PHY31 MMD7 clear; PHY5 reg0x0b clear-bits-`f0` block is **skipped on
     d23-dk**; d23-dk clears PHY0..4 `reg0x14` bit5 and BMCR bit15; PHY31
     reg `0x10=0x6860`, reg0=`0x9040`; clear ESS MMIO `0x66c+0xc*i` bit21
     and set MMD7 `0x8028=0x001f`; PSGMII MMIO `0x1b4=0x2200`,
     `0x288=0x8380`; per-port PHY init (debug-port writes, reg4=`0x11e1`,
     BMCR=`0x0800` power-down).
   - `phy_setup` init: default all-baseT advertisement; BMCR `0x0800`.
3. Port open (`sfp1`): TX_DISABLE raw=1; PHY4 reg31=`0x0503` (mode3 combo,
   fiber page, bits8+10, clears strap bits4/5); QCA reset/wake (clear bit11,
   set bit15, poll, BMCR=`0x1200`); EEE disable (MMD3 `0x805d=0x1000`, MMD7
   `0x3c=0`); default set_settings writes PHY4 reg4/reg9 and BMCR `0x1200`.
4. First poll after module insertion (GPIO24=0): read EEPROM A0 (0x50) via
   `i2c_sfp_try_get`, validate checksums; EEPROM[6]&8 and PN != `SP7041-E`
   => log `set mac mode sgmii:1 100base-fx:0`; set PHY4 reg31 bit8; BMCR
   `|=0x1200` (AN restart). Status link = QCA8072 BMSR link gated by
   `!rx_los` (normal flag state); module presence is a separate status bit;
   reported speed 1000/full (100 only for 100BASE-FX hint).
5. Module 88E1111 is never accessed over MDIO-over-I2C; it remains in its
   power-on mode 0xC/reg27 `0x829c` and its copper page handles copper
   negotiation. The exact host/module mechanism for 100 Mbit/s copper is open
   (section 4); RouterOS still reports 1 Gbps/full because its status code
   forces speed 1000 for the generic 1000BASE-T classification.

**What OpenWrt needs to do:**

- Drive the QCA8072 combo port as a generic 1000BASE-T copper-SFP-capable
  fiber port (mode 3, fiber page, `reg31=0x0503` with strap bits 4/5 cleared),
  not reject SGMII-selected modules, and not require SGMII-only behavior.
- Perform the QCA8072 package/PSGMII reset/calibration/wake sequence (or a
  hardware-proven subset) at boot and on port enable/disable, including PHY5
  `reg0` pulse/`reg0x1a`, PSGMII MMIO `0x1b4=0x2200`/`0x288=0x8380`,
  per-PHY packet-loopback calibration/MMD7 sequence, PHY4 BMCR
  `0x1200`/`0x0800`, and EEE disable (MMD3 `0x805d=0x1000`, MMD7
  `0x3c=0`). Verify whether RouterOS actually executes the QCOM branch
  (section 2.2.0).
- Read/poll module presence/LOS GPIOs and EEPROM (A0 via I2C 0x50; A2 via
  0x51 if byte `0x5c` bit 6 set), apply the generic 1000BASE-T classification
  (`100base-fx=0`, bit8 set), report link from PHY4 BMSR cleared on LOS
  (module presence as separate status; optionally force down if absent), and
  report full-duplex 1000 (or 100 for 100FX hint). Determine by hardware test
  what host rate actually occurs during 100 Mbit/s copper operation.
- Leave the module 88E1111 unconfigured (or keep any Marvell driver's chosen
  interface mode consistent with the host QCA mode), and validate with
  hardware whether the remaining reg31 bits 4/5, MMD7 `0x807e`, package
  calibration, PHY5 reg0x0b (vs DT `<300>`), PSGMII 0x288 and TX_DISABLE
  polarity differences are required.

---

## Follow-up verification summary (this revision)

- `qcom,ipq4019` check: exact literal/call relocations confirmed in both
  `ath8327_reset` and `ath8327_start`; no QCA807x init exists outside the
  `ath8327_reset` QCOM branch. Open item narrowed to runtime FDT/kernel alias
  vs generic-branch sufficiency.
- PHY4 reg `0x1f`: confirmed only three writers (reset full `0x8500`, enable
  full `0x0503`, insertion RMW bit8); bits 4/5 (`0x30`) are the exact
  difference from OpenWrt's `0x0533`.
- PHY5 reg `0x0b` clear-bits-`f0` is board-gated and **skipped on d23-dk**;
  RouterOS ignores the OpenWrt DTB's `qcom,tx-drive-strength-milliwatt=<300>`,
  and the `<300>` property comes from inherited `qcom-ipq4019.dtsi`, not the
  vendor `dtb_config`.
- MMD7 `0x807e` is absent from all 291 RouterOS modules. MMD7 `0x8028` is the
  MDIO broadcast-write control (bit15 enable toggled `0x801f`→`0x001f`) of
  the QCOM-branch packet-loopback calibration, which runs on PHY0..4 if the
  QCOM branch is taken.
- Corrected PSGMII MMIO `0x288` back to `0x8380` for d23-dk (`0x8580` belongs
  to the other named board branches).
