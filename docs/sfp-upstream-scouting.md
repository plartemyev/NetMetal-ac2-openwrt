# SFP upstream scouting and maintainer-style review (2026-12-24)

Scope: prepare submission of the copper-SFP kernel change (`qca807x`)
upstream, record the current netdev/phylib/SFP picture and review procedures,
and capture the maintainer-style review of our patch.

The Linux tree state referenced here is `torvalds/linux` master at
2026-12-24 (`7.4.0`, 7.5 merge window open). Relevant fetched reference files
used for the review are kept in the gitignored `tmp/sfp-upstream/`.

## Summary decisions

- Our current patch is **not submittable as-is**: it targets the pre-`phy_port`
  6.18 `qca807x_sfp_insert()` API which was removed in January 2026, so it
  does not apply to current upstream.
- Current upstream **already accepts and links the 1000BASE-T copper SFP
  without any `qca807x` patch**; this was verified by RAM booting Linux 7.4
  with unmodified `qca807x` (see "RAM verification on Linux 7.4" below).
  The original SGMII acceptance patch is **not needed** on current upstream.
- The OpenWrt board fix (`tx-disable-gpios` active-low) is independent and
  belongs to board support, not the netdev submission.
- `net-next` is closed until 2027-01-04. Do not post non-RFC net-next content
  before then.

## Upstream activity and roadmap

### `phy_port` is the current SFP/PHY-port idiom

- Maxime Chevallier's **`phy_port`** series (v22) was applied
  2026-01-13 (`589e934d2735` / `333c29a27f96`, etc.). It introduced
  `struct phy_port`, `phy_port_ops`, and `.attach_mii_port` /
  `.attach_mdi_port` callbacks, and made generic phylib SFP handling
  mandatory for PHY drivers (`bad869b5e41a`, phylib SFP helpers made static).
- `qca807x` was converted in the same series by `154bc3b66c31`
  (`net: phy: qca807x: Support SFP through phy_port interface`):
  `qca807x_sfp_insert()` and `qca807x_sfp_ops` were removed. Current
  `qca807x` uses `qca807x_attach_mii_port()` to advertise
  `PHY_INTERFACE_MODE_1000BASEX` and `PHY_INTERFACE_MODE_100BASEX`, and
  `qca807x_configure_serdes()` as `phy_port_ops.configure_mii`.
- `at803x` conversion (`4e26a284b9`) is the closest precedent for copper
  SFP compatibility: `at8031_attach_mii_port()` adds
  `PHY_INTERFACE_MODE_SGMII` as a degraded compatibility workaround and
  `at803x_configure_mii()` warns
  `"module may not function if 1000Base-X not supported"` when SGMII is
  selected.
- A follow-up series (`net: phy_port: SFP modules representation and
  phy_port listing`) landed in October 2026 (`51ebb13c1d`, `b8335326fe`,
  `9e7cd33faf`, `9fd93893b6`): SFP cages, SFP modules and MAC-driven SFP
  cages are represented as `phy_port` objects and tracked in
  `phy_link_topology`; `Documentation/networking/phy-port.rst` documents
  the model. Its "Next steps" note says port settings/selection are not yet
  controllable and points to the MII mux framework.
- MII muxing (`phy_mux`, 12 patches) was posted as v1 on 2026-12-04 and is
  under review, not merged. Do not depend on it.

### SFP core and phylink activity in 2026

- SFP core changes are mostly module quirks (XGSPON/SFP+ ONT sticks, TP-LINK
  SM410U, Hisense GPON LOS, XikeStor, HORACO, etc.), SMBus/I2C presence
  detection support, and teardown/hwmon fixes
  (e.g. `net: sfp: disable state-machine work before releasing GPIOs`,
  `remove hwmon device during SFP teardown`). No move away from the generic
  phylib/phylink SFP path.
- phylink gained inband improvements, including treating PSGMII as an
  inband-capable interface (`5ba017f9ef`, 2026-08), allowing PHY attach in
  802.3z inband mode (`e5db987f5d`), replay/stop fixes, and
  `phylink_mac_interrupt`.
- phylib cleanup direction: `phy_attach()` removed (2026-03), legacy PHY
  fixup support factored out and marked legacy, netdev remains skeptical of
  `devm_*`/`cleanup.h` constructs (`guard()` discouraged in functions >
  20 lines; direct `__free()` in drivers discouraged).

## Is the patch still needed on current upstream?

Code inspection of current master (`tmp/sfp-upstream/`) suggests the
`qca807x` patch may be **unnecessary** for accepting 1000BASE-T SFPs:

1. `phy_port_update_supported()` (`drivers/net/phy/phy_port.c`) derives
   `port->supported` for an MII SFP cage port (no `mediums`) from
   `port->interfaces`.
2. `phy_caps_from_interface(PHY_INTERFACE_MODE_1000BASEX)` returns
   `LINK_CAPA_1000HD | LINK_CAPA_1000FD`, and `link_caps[]` is built from
   ethtool `link_mode_params` by **speed/duplex only** (`phy_caps_init`).
   Thus any 1000/full link mode, including `1000baseT_Full`, is included in
   the mask derived from `1000BASEX` support.
3. `phy_sfp_module_insert()` does
   `linkmode_and(sfp_support, port->supported, caps->link_modes)`; for a
   1000BASE-T SFP this is non-empty, and `sfp_select_interface()` selects
   `PHY_INTERFACE_MODE_SGMII` because it checks `1000baseT_Half/Full` before
   `1000baseX_Full`.
4. It then calls `port->ops->configure_mii(port, true, iface)`.
   `qca807x_configure_serdes()` currently ignores `interface` and programs
   the PSGMII combo/fiber path, returning success. So the module insert
   succeeds on current master, even though `SGMII` is not in
   `port->interfaces`.

Caveats:
- This behavior depends on the coarse speed/duplex capability mapping and
  the fact that `configure_mii` ignores its `interface` argument; it may be
  accidental rather than intended. If `qca807x_attach_mii_port()` later gets
  a warning for SGMII (or the capability mapping is tightened), a patch
  similar to `at8031` could still be desirable for diagnostics/clarity.
- `phy_port_update_supported()` currently clears manually populated
  `port->supported` when `port->mediums == 0` before deriving from
  interfaces, so `at8031`'s claimed restriction to `1000BaseT_Full` is not
  preserved on master. Any patch that tries to restrict modes via
  `port->supported` needs a core fix or different approach.
- The old 6.18 negative control (`Incompatible SFP module inserted`) is not
  evidence about current master behavior; it must be re-tested on a kernel
  with `phy_port`.

Verification plan and result: see "RAM verification on Linux 7.4" below;
the patch is not needed for acceptance/link on current upstream. A separate
ordering bug was found for built-in SFP core with the module present at
boot; see that section.

## RAM verification on Linux 7.4 (2026-12-24)

A Linux 7.4.0 RAM test image was built using the OpenWrt ipq40xx patches
(700-712 for ipqess / qca8k-ipq4019 / DSA OOB) and the board DTS, with
**unmodified upstream `qca807x`/`phy_port`**. Test-only adjustments needed
for the detached OpenWrt staging environment:
- DTS used explicit MAC addresses instead of OpenWrt's
  `mikrotik,routerboot-nvmem` nvmem provider; the OpenWrt `qca8k-ipq4019`
  PSGMII self-test was patched to skip port 5 (SFP) because the SFP core
  switched PHY4 to fiber mode before the OpenWrt-specific PSGMII
  calibration loop ran;
- USB logging/watchdog test initramfs (see below) was used.

Result with unmodified upstream `qca807x`:
- The `sfp` module EEPROM is read and `phy_sfp_module_insert()` succeeds
  (`Module state: present`; no "incompatible SFP module" error).
- However, when the SFP core is built-in (`CONFIG_SFP=y`) and a module is
  present at boot, `qca807x_configure_serdes()` runs during PHY probe
  (before `qca807x_config_init()`), and later
  `qca807x_phy_package_config_init_once()` rewrites `QCA807X_COMBO_ADDR`
  (PHY4) `QCA807X_CHIP_CONFIGURATION` mode bits to `PSGMII_ALL_COPPER`
  (`reg31 = 0x0500`), wiping the fiber-mode selection. The link then stays
  down (`tx_disable=1`, `rx_los=1` initially, `Link detected: no`).
- Re-running SFP insert after `config_init` (by unbinding/rebinding the
  `sfp` platform driver, equivalent to hotplugging the module after boot)
  makes `qca807x_configure_serdes()` run again: PHY4 `reg31 = 0x0513`,
  `reg26 = 0x0013`, `ethtool sfp1` reports `Speed: 1000Mb/s`, `Duplex:
  Full`, `Port: FIBRE`, `Link detected: yes`, SFP state `link_up`,
  `rx_los=0`, `tx_disable=0`; ping to the C7 partner (`10.77.0.1`) passes
  and SFP counters move with zero error counters.

Conclusion: the original patch's SGMII acceptance is **not needed** on
current upstream. The boot-present-module failure is a **separate ordering
bug**: `qca807x_phy_package_config_init_once()` overwrites the combo port
firmware mode after `phy_sfp_module_insert()` configured it. A real
upstream fix would preserve/reapply the active SFP serdes mode across
`config_init` (or ensure package config init completes before generic SFP
module insert), rather than adding SGMII to `port->interfaces`.

### Test harness notes (for future RAM iterations)

- Watchdog: armed the IPQ4019 KPSS watchdog in the ARM decompressor and via
  `qcom_wdt`; a static petter opened `/dev/watchdog` from `/init`, with a
  deadline marker created by rc.local so userspace/kernel hangs reset the
  board. `WATCHDOG_HANDLE_BOOT_ENABLED` was disabled; `WATCHDOG_NOWAYOUT`
  enabled.
- USB logs: `/init` mounted the USB flash drive (`vfat,sync`) before
  `switch_root` and wrote `init-boot.log` (full dmesg plus
  `/sys/kernel/debug/sfp/state`) and a live `/dev/kmsg` stream
  (`kernel-live.log`). This captured failures even when OpenWrt network
  init hung. RouterOS exposes the drive as `usb1-part1/...` and its SSH
  server supports SCP (`scp admin@<router>:usb1-part1/init-boot.log .`), so
  logs can be fetched from RouterOS without booting a second OpenWrt image.
- Netconsole: the existing UDP 1514 listener is for HAL8999; use a separate
  port/listener. A cmdline/dynamic target on `eth0` does not reach the wire
  through the DSA switch; configuring a dynamic netconsole target on
  `br-lan` after network setup delivered messages to `172.16.0.22:6666`.
- RouterOS inter-boot: RouterBOOT one-shot netboot is controlled via
  RouterOS `/system routerboard settings set boot-device=try-ethernet-once-then-nand`.
  Direct OpenWrt-to-OpenWrt reboot without RouterOS would need kexec
  (`CONFIG_KEXEC`/`ARCH_SUPPORTS_KEXEC` requires `PM_SLEEP_SMP` on SMP
  ARM32 plus kexec-tools) or writing RouterBOOT soft_config; the normal
  RouterOS reboot is still needed for netboot unless that is set up.

## Maintainer-style review of our patch

Artifacts reviewed: `tmp/sfp-upstream/inner-713.patch` (inner Linux patch
extracted from `patches/openwrt-0002-ipq40xx-add-QCA8072-copper-SFP-support.patch`),
`docs/sfp-cleanroom-implementation.md`, `docs/sfp-openwrt-research.md`,
`docs/sfp-routeros-behavior-spec.md`, `docs/hardware-spec.md`, and current
upstream reference files.

Verdict: **NACK / Changes Requested / Needs rebase**.

Blocking issues:
1. **Rebase to `phy_port` required.** Inner patch fails to apply to current
   master (`Hunk #1 FAILED at 655`). Must not send the OpenWrt wrapper to
   netdev; must use real `[PATCH net-next]` commit after net-next reopens
   (or `[RFC net-next]` now).
2. **Technical description is misleading.** QCA8072 combo SerDes is
   1000BASE-X/100BASE-FX, not SGMII. The tested OTSFP-TX 88E1111 stays in
   default 1000BASE-X mode (`reg27=0x829c`). Rebased change must describe
   SGMII selection as degraded fallback and warn as `at8031` does; do not
   claim host 10/100 Mbps SGMII support from the forced 100BASE-TX copper
   test.
3. **Supported-mode interaction.** See `phy_port_update_supported()` notes
   above; adding SGMII advertises the full 10/100/1000BASE-T half/full
   capability group, and manual masks are currently wiped for medium-less
   MII ports.
4. **Commit message/cover letter.** Needs accurate before/after behavior on
   net-next (not 6.18), hardware testing paragraph naming exact platform,
   module, link/traffic/throughput/hotplug/negative control, and explicit
   untested items (1000BASE-X fiber loopback, 100BASE-FX, SGMII-only
   module). Human `Signed-off-by` DCO only; no AI sign-off; disclose tool
   use in cover letter; `Assisted-by` tag was removed in Oct 2026.
5. **Validation gaps.** All hardware results are on 6.18, none on rebased
   net-next code; 1000BASE-X fiber optical loopback not yet validated;
   only one copper module tested. Board DTS active-low polarity itself is
   hardware-verified and correct, but is not a netdev item.

OpenWrt carry note: if kept before upstream merge, move the generic kernel
patch to `target/linux/generic/pending-6.18/` (or `backport-6.18/`) with
`Link:` provenance instead of keeping it under `ipq40xx/patches-6.18/` in
the board PR.

## Netdev review and submission procedures (2026)

From `Documentation/process/maintainer-netdev.rst`,
`Documentation/process/generated-content.rst`,
`Documentation/process/submitting-patches.rst`:

- Posting: `git format-patch --subject-prefix='PATCH net-next'` for
  features; `net` only for fixes; `RFC net-next` allowed anytime including
  while net-next is closed. Plain-text `git send-email`; no attachments.
- Recipients via `scripts/get_maintainer.pl`: for `qca807x.c`
  (`ETHERNET PHY LIBRARY`): Andrew Lunn, Heiner Kallweit, reviewer
  Russell King, `netdev@vger.kernel.org`; `SFF/SFP/SFP+`: Russell King;
  `NETWORKING [ETHTOOL PHY PORT]`: Maxime Chevallier (auto-selected via
  `phy_port` keywords if touched); CC qca807x authors Robert Marko and
  Christian Marangi from git history.
- Patchwork status workflow; pw-bot status commands optional; patch status
  triage typically within 48 h; be patient, no "ping" mails; if thread idle
  > 1 week, describe best guess and ask, or post next version.
- Repost rules: at least 24 h between versions; post new version as a new
  thread with changelog and `Link:` to previous posting; resend full series;
  max 15 patches in a single series and max 15 outstanding per tree.
- Checks: `checkpatch.pl --strict`; `allyesconfig` and `allmodconfig` builds
  with `W=1`; test on `net-next` (not stable/linux-next); selftests/KUnit
  encouraged where applicable. Do not post just to trigger patchwork checks.
- Review/commit requirements: commit message must state symptom, root
  cause, rationale, and testing (hardware for driver changes); no trivial
  cleanup patches; reverse xmas tree local variable ordering; follow format
  precedence; devm/cleanup.h constructs acceptable but not preferred and
  `guard()`/`__free()` guidance as above.
- Bug fixes (Sept/Oct 2026 updates): must state discovery method (manual
  inspection, AI agent, syzbot, etc.), validation/how confirmed, whether
  reproduction needed kernel modification/error injection, and testing
  against reproducer/selftests; coding agents must refuse to write a commit
  message without discovery method and default to saying untested. Our
  change is a compatibility enhancement, not a bug fix, unless framed
  otherwise.
- AI/LLM policy: AI agents must not add `Signed-off-by`; only the human
  submitter certifies DCO. `Assisted-by` was removed (Oct 2026 Maintainers
  Summit); disclose tool use in the cover letter per
  `generated-content.rst`. netdev recognizes two LLM review services
  (`sashiko.dev`, `netdev-ai.bots.linux.dev`); authors are expected to
  handle AI review feedback on the list and are encouraged to run LLM review
  before posting.
- Stable: explicit `CC: stable@vger.kernel.org` is now allowed per standard
  stable rules; use proper `Fixes:` tags.
- Reviewers are encouraged to do deep technical review, not just process or
  style; a `Reviewed-by` means reviewed to the reviewer's ability.

## Next steps

1. Decide the actual goal given the "patch may be unnecessary" finding:
   likely no Linux patch is needed if current `phy_port` already accepts the
   module; alternatively submit a small clarity/warning patch modeled on
   `at8031` only if diagnostics or explicit capability restriction is
   wanted.
2. Build and RAM-boot a test image with current upstream `phy_port` behavior
   (or verify via test-only emulation in 6.18) with the OTSFP-TX module and
   record SFP state/dmesg/PHY registers.
3. If a Linux patch is still warranted: rebase on net-next after 2027-01-04,
   possibly include a `phy_port_update_supported()` core prep fix (CC
   Maxime Chevallier), repeat hardware validation including fiber loopback,
   then post with full cover letter/commit message and generated-content
   disclosure.
4. Keep the board support PR independent (`tx-disable-gpios` active-low);
   carry any pending kernel patch in OpenWrt generic with `Link:` only if
   needed before upstream kernel bump.
