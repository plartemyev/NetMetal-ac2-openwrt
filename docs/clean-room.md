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
     source tree in `tmp/openwrt-snapshot` only (commit
     `56161168d7f28346aaa11e87ee225c27f3d1a9c2`, kernel 6.18).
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
     succeeded. Produced initramfs (8,015,148 bytes), sysupgrade
     (8,454,715 bytes) and sysupgrade-v7 (8,454,715 bytes) images, all within
     the 15 MiB (`0xf00000`) firmware partition. Built DTB contains the new
     hardware nodes; manifest includes the requested SFP/I2C/LTE packages;
     rootfs contains the board.d, caldata hotplug and upgrade changes.
     `dt-validate` still reports pre-existing OpenWrt/upstream-style schema
     warnings (legacy LED/hog node names and patched IPQ4019 nodes), not
     failures in the added SFP/I2C/PHY definitions.
   - Hardware-only checks remain for the next maintenance window.

## Current clean-room deliverables

- `docs/hardware-spec.md` — hardware specification (reverse-engineering
  output).
- `docs/clean-room.md` — this process record.
- `patches/openwrt-0001-ipq40xx-add-support-for-MikroTik-NetMetal-ac2.patch`
  — clean-room OpenWrt implementation (Phase 2/3 code, not yet hardware
  validated).

## Hardware verification still required

The spec marks the UART pinmux, USB-A controller assignment, LED GPIO
function validation, SFP fiber mode and LTE modem behaviour as requiring the
next maintenance window. Nothing in this offline pass rebooted or wrote to
the router.
