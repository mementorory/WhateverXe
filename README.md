# WhateverXe (Fork with Empty OpRegion Mailbox 5 eDP Patch)

[Português (Brasil)](README.pt-BR.md) | [日本語](README_ja.md)

This repository is a public fork of [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe) (based on **WhateverXe 0.9.0**) that adds a targeted fix enabling internal eDP handoff and **Metal graphics acceleration on macOS 15 Sequoia** for Alder Lake / Raptor Lake laptops whose BIOS leaves Intel OpRegion Mailbox 5 EDID empty (validated on **ASUS Vivobook 15 X1504V**, Intel Core i5-1334U, Intel Iris Xe `8086:A7A1`).

> **Disclaimer:** Modifying OpenCore, ACPI, or kexts can prevent macOS from booting. Always keep a tested rescue USB flash drive with a working EFI backup before making any changes.

WhateverXe is a Lilu plugin, derived from WhateverGreen, that adapts Apple graphics drivers for selected Intel Xe-LP integrated GPUs.
Use this fork's **RELEASE** `WhateverXe.kext` together with the latest upstream [WhateverXe Graphics](https://github.com/b00t0x/WhateverXe-Graphics/releases) and [AMFIAnchor](https://github.com/b00t0x/AMFIAnchor/releases/latest) releases. See [CHANGELOG](CHANGELOG.md) for upstream release notes.

## What Changed in This Fork

Compared to upstream `b00t0x/WhateverXe` (`v0.9.0`, commit `6a92835`), this fork contains one focused change (commit `ffff3ed` on branch `fix-x1504v-empty-mbox5`):

- **Problem solved (7 MB / `No Kext Loaded` / no Metal):** Some Alder Lake / Raptor Lake laptop firmwares (including the ASUS Vivobook 15 X1504V) set VBT BDB 40 `panel_type = 0xFF` (select panel by PnP ID from BDB 42) while leaving Intel OpRegion Mailbox 5 completely zeroed (`blocks = 0`) or absent. In upstream 0.9.0, `XELP::VBT::panelEDID()` returned `nullptr` for both a cleanly absent Mailbox 5 and a corrupted EDID, preventing `panelFacts()` from using the existing Linux `i915`-style profile-0 fallback. As a result, the internal eDP panel was rejected, the active eDP GOP was not recognized, framebuffer/accelerator preflight failed, and macOS stayed on the unaccelerated 7 MB firmware framebuffer without Metal.
- **Code change — [`WhateverXe/kern_vbt.hpp`](WhateverXe/kern_vbt.hpp):**
  - Introduces `XELP::VBT::PanelIdentity` (`edid`, `absent`) to distinguish a cleanly absent OpRegion Mailbox 5 EDID from corrupt identity data.
  - Validates the OpRegion header (`IntelGraphicsMem`, size >= 8) in `panelEDID()` and marks `absent = true` only when Mailbox 5 is not advertised (`!(boxes & 0x10)`) or when the Mailbox 5 header is `0` with its entire payload (`0x1c04..0x1fff`) zeroed.
  - Validates full BDB 41/42 structural integrity (no duplicate blocks, valid pointer layout if present, and all 16 `0xFFFF` terminators) in `panelMatches()` before allowing the existing profile-0 fallback (`ports.panel.inferred = true`) on Alder Lake-H/P/U, Raptor Lake-H/P/U, and Alder Lake-N.
  - Strictly preserves rejection for corrupt EDIDs (invalid signature, checksum, or block counts `2`/`3`), non-zero reserved header bits, residual non-zero Mailbox 5 bytes, malformed BDB 41/42 tables, and Tiger Lake / Alder Lake-S / Raptor Lake-S paths.
- **Unit tests & contract docs — [`tests/firmware_panel_identity.cpp`](tests/firmware_panel_identity.cpp) and [`tests/README.md`](tests/README.md):**
  - Adds coverage for cleanly absent Mailbox 5 EDID (both zeroed payload and absent Mailbox 5 flag) across Alder Lake-P, Raptor Lake-P, and Alder Lake-N, while retaining strict rejection checks for corrupt EDIDs, residual Mailbox 5 bytes, malformed/duplicate BDB 41/42 blocks, and unsupported families.
- **Unchanged upstream components:** `AMFIAnchor`, `AMFIAnchorInjector.kext`, and the `WhateverXe-Graphics` AuxKC installer are **not** modified in this repository; they are used directly from upstream releases alongside the OpenCore prerequisites below to ensure AuxKC builds and loads cleanly.

## Validated Hardware & Environment

- **Laptop:** ASUS Vivobook 15 X1504V
- **CPU / iGPU:** Intel Core i5-1334U (Raptor Lake-U), Intel Iris Xe Graphics (`8086:A7A1`, rev `04`, 80 EU)
- **Internal display:** eDP (1920×1080)
- **BIOS DVMT Pre-Allocated:** 64 MB (works natively without `-igfxdvmt` or `framebuffer-stolenmem`)
- **macOS:** macOS 15 Sequoia
- **Bootloader:** OpenCore (with upstream `Lilu`, `AMFIAnchor` + `AMFIAnchorInjector`, and `WhateverXe-Graphics` AuxKC)

## Compatibility

| macOS | Required version |
| --- | --- |
| Big Sur | 11.7.11 |
| Monterey | 12.7.6 |
| Ventura | 13.7.8 |
| Sonoma | 14.8.9 |
| Sequoia | 15.8.x |
| Tahoe | 26.7 or newer |

Sequoia and Tahoe accept compatible updates within their OS family. Future Apple changes may require an update to WEX or Graphics.

### Tested on hardware

- Tiger Lake-U: 48- and 80-EU configurations.
- Alder Lake-N: 16- and 24-EU configurations.
- Twin Lake: 32-EU configurations.
- Alder Lake-H: 96-EU configurations, including single-channel operation.
- Alder Lake-P: 96-EU configurations.
- Alder Lake-S: UHD Graphics 770.
- Raptor Lake-U: 48- and 80-EU configurations (including internal eDP with empty OpRegion Mailbox 5 on ASUS Vivobook 15 X1504V).

See [tested features and known issues](#tested-features-and-known-issues) for OS coverage and display configurations. PCI IDs are listed in [device selection](docs/device-selection.md).

### Expected to work, not yet tested on hardware

- Other supported Tiger Lake-U/H35 configurations, including 96 EU, and Tiger Lake-H45.
- Other supported Alder Lake-N / Twin Lake configurations.
- Other supported Alder Lake-H/P/U and Raptor Lake-H/P/U configurations.
- Other supported Alder Lake-S/HX and Raptor Lake-S/HX configurations.
- Internal eDP on Alder Lake-N / Twin Lake and Alder Lake-H/P/U / Raptor Lake-H/P/U outside the tested ThinkPad X13 Gen 3 and ASUS Vivobook 15 X1504V configurations. Brightness control supports PCH PWM and standard VESA AUX. Panel-specific OLED and Intel HDR brightness controls remain unverified.

### Further implementation required

- Rocket Lake-S: display control requires additional support.

### No support planned

- Xe-LPG, including Meteor Lake integrated graphics.
- Xe2 and later graphics architectures.

## OpenCore & BIOS Prerequisites

Before installing `WhateverXe-Graphics` and rebuilding AuxKC, confirm these required settings (always test on a rescue USB EFI first):

- **OpenCore kexts (exact ordering):**
  1. `Lilu.kext` (1.7.2 or later)
  2. `WhateverXe.kext` from this fork's **RELEASE** build (must load **after** `Lilu.kext`)
  3. [AMFIAnchor](https://github.com/b00t0x/AMFIAnchor/releases/latest) and [`AMFIAnchorInjector.kext`](https://github.com/b00t0x/AMFIAnchor/tree/main/Injectors) configured per the [AMFIAnchor OpenCore instructions](https://github.com/b00t0x/AMFIAnchor/blob/main/README.md#install-with-opencore)
- **Disable conflicting kexts/patches:**
  - Do **not** enable `WhateverGreen.kext` together with `WhateverXe.kext`.
  - If migrating from `AMFIPass 1.4.1 Mod`, remove it from OpenCore. Keep AMFI enabled (`amfi=0x80` and `ipc_control_port_options=0` are unnecessary).
  - If you use [OCLP](https://github.com/dortania/OpenCore-Legacy-Patcher) for other root patches, load OCLP's `AMFIPass` after `AMFIAnchor` and `AMFIAnchorInjector`.
- **Kernel & SIP settings in `config.plist`:**
  - `Kernel > Quirks > DisableIoMapper = True` (required so the iGPU uses physical DMA without the system IOMapper/VT-d mapper).
  - Standard 12th/13th Gen Intel CPUID emulation (`Kernel > Emulate > Cpuid1Data` / `Cpuid1Mask`) as required by OpenCore to boot macOS on Alder Lake / Raptor Lake CPUs.
  - `NVRAM > Add > 7C436110-AB2A-4BBB-A880-FE41995C9F82 > csr-active-config = 03080000` (`0x803`) so macOS allows installing and rebuilding the AuxKC.
- **Required `boot-args`:**
  ```text
  -allow3d -disablegfxfirmware
  ```
- **iGPU `DeviceProperties`:**
  - Do **not** spoof `device-id` or `AAPL,ig-platform-id`; GPU selection is automatic.
- **BIOS DVMT Pre-Allocated:**
  - **96 MB** is recommended where available in BIOS/UEFI.
  - **64 MB** (such as on ASUS Vivobook 15 X1504V) works natively — `-igfxdvmt` and `framebuffer-stolenmem` are **not** required.
  - Only if BIOS DVMT is fixed at **60 MB**, add `-igfxdvmt` and set the `DeviceProperties` listed under [DVMT](#dvmt).

## Installation & Metal Verification

1. **Back up and prepare a rescue USB:** Copy your working EFI to a bootable USB flash drive before making changes.
2. **Update OpenCore:** Add `Lilu.kext` (1.7.2+), the **RELEASE** `WhateverXe.kext` built from this fork (after Lilu), `AMFIAnchor`, and `AMFIAnchorInjector.kext`. Apply all settings from [OpenCore & BIOS Prerequisites](#opencore--bios-prerequisites) and [Configuration](#configuration).
3. **Boot macOS and install Graphics (AuxKC):** Boot macOS 15 Sequoia with the updated OpenCore configuration, install the latest [WhateverXe Graphics pkg](https://github.com/b00t0x/WhateverXe-Graphics/releases) following the [package install guide](https://github.com/b00t0x/WhateverXe-Graphics#install), wait for the AuxKC rebuild to finish without errors, and restart.
   - `WhateverXe-Graphics` installs under `/Library` and rebuilds AuxKC without patching System files or snapshots. If you previously installed an older Xe System root patch, restore it before installing.
4. **Verify Metal acceleration:**
   - Open **Apple menu → About This Mac → More Info → System Report → Graphics/Displays**.
   - Confirm that your iGPU shows **Intel Iris Xe Graphics**, proper VRAM (no longer `7 MB`), and **Metal Support: Metal 3** (and no longer `No Kext Loaded`).

## Configuration

### Required boot arguments

Add to OpenCore's `boot-args`:

```text
-allow3d -disablegfxfirmware
```

### DVMT

Set **DVMT Pre-Allocated to 96MB** in BIOS/UEFI where possible (64MB also works natively without extra DVMT overrides).
If it is fixed at **60MB**, also add `-igfxdvmt` and set these iGPU properties under `DeviceProperties > Add` (usually `PciRoot(0x0)/Pci(0x2,0x0)`):

| Property | Type | Value (hex) |
| --- | --- | --- |
| `framebuffer-patch-enable` | Data | `01000000` |
| `framebuffer-stolenmem` | Data | `0000C003` |

These settings are unnecessary at 64MB or 96MB and do not increase firmware-allocated memory.

### Other settings

- On a Tiger Lake machine with no internal eDP panel connected, add `-wex-no-edp` to skip polling the absent panel during startup. Use this only when the internal panel is physically absent or disconnected. External DP/HDMI outputs remain available.
- On a Tiger Lake laptop whose internal eDP panel goes dark as macOS takes over from the boot screen, try `-wex-tgl-edp-keep`. It can keep the working firmware display mode at startup, including its lower color depth. Remove the argument to let macOS select the depth normally.
- Add `SSDT-PNLF` for internal-display brightness control.
- GPU selection is automatic; a `device-id` override is normally unnecessary.
- Alder Lake-N / Twin Lake and Alder Lake-H/P/U / Raptor Lake-H/P/U select tiling automatically. Do not use `-yTileDisable`; `AAPL,GfxYTile` is unnecessary.

## Tested features and known issues

The common regression checks cover Metal, OpenGL, OpenCL, hardware H.264 encode/decode and HEVC decode. The table summarizes OS coverage and configuration-specific display features.

| Configuration | Verified coverage |
| --- | --- |
| Tiger Lake mini PCs | Big Sur–Tahoe: 80 EU, two 1080p60 displays, display off/on, Safari video and Widevine |
| Tiger Lake laptops | Big Sur–Tahoe: 48 EU, internal eDP and brightness, HDMI/USB-C, up to three displays and display off/on |
| Alder Lake-N mini PCs | Big Sur–Tahoe: 16/24 EU, two 1080p60 HDMI displays and display off/on |
| Alder Lake-N / Twin Lake laptops | MicroPC 2 and MiniBook X N100 on Big Sur/Tahoe: MIPI DSI, brightness, rotation, display off/on and HDMI/USB-C coexistence. MicroPC 2: HiDPI and up to three displays; MiniBook X N100: optional 60 Hz |
| Raptor Lake-U laptops | MiniBook X U300 on Big Sur/Tahoe: internal MIPI DSI, brightness, rotation, HiDPI and up to two USB-C displays (50 Hz; optional 60 Hz on Big Sur). ASUS Vivobook 15 X1504V (i5-1334U, 80 EU) on Sequoia: internal eDP (1920×1080) and Metal acceleration via empty-Mailbox-5 fallback |
| Alder Lake-H | Big Sur–Tahoe: 96 EU, three displays using HDMI and a DP-to-HDMI adapter. Single-channel `4626` graphics acceleration checked on Big Sur |
| Alder Lake-P laptop | ThinkPad X13 Gen 3 on Sequoia/Tahoe: internal eDP (1920×1200), brightness, display off/on and up to three displays using HDMI and USB-C. On Tahoe, we also tested starting up with the lid closed on HDMI or USB-C and opening the lid to use the internal display |
| Alder Lake-S | Big Sur–Tahoe: UHD 770, HDMI/DP/USB-C and up to three displays; Safari video, with Widevine checked on Big Sur/Tahoe |

MIPI DSI support is **experimental**, limited to the tested GPD MicroPC 2 and CHUWI MiniBook X N100/U300 panels. Do not expect it to work on other devices.

System sleep/wake support is **experimental**. Tested configurations are MiniBook X N100/U300 (MIPI DSI) on Big Sur and Tahoe with model-specific ACPI settings, using the internal display alone or up to two external displays. Other models, OS versions and prolonged DarkWake cycles remain unverified.

### Known issues and limits

- A USB-C display may stay black after reconnection.
- DisplayPort reconnection can cause black screens or freezes. On Alder Lake-S, DisplayPort output can be slow to start or resume.
- Some image-conversion operations can crash applications.
- Some compute and simultaneous video workloads can still hang the GPU.
- Low-latency hardware H.264 encoding can drop frames on Big Sur.
- On the tested Alder Lake-H system, low-latency hardware H.264 session creation fails on Big Sur through Tahoe.
- Safari video may occasionally drop frames. FairPlay-protected playback is unsupported.
- Up to three displays are supported. Resolutions beyond the tested configurations remain unverified.
- Some connector layouts and backlight methods, MST and Thunderbolt-managed outputs are unsupported.

### Roadmap

- Complete DisplayPort, USB-C and internal-display support on Alder Lake-N / Twin Lake and Alder Lake-H/P/U / Raptor Lake-H/P/U.
- Improve display reconnection reliability and extend system sleep/wake coverage.

## Build and test

Requires macOS, Xcode command-line tools, Python 3.9+, MacKernelSDK and Lilu 1.7.2 development headers/library. Place `MacKernelSDK/` and `Lilu.kext/` in the repository root, or pass `--sdk` and `--lilu`.

```sh
python3 tools/build.py --release
python3 tools/test.py
```

Output is under `build/`. AppleIntelTGLCompat is built here and distributed through Graphics. Optional exact-donor tests accept `--donor` and `--accelerator` paths. You can also build **DEBUG** and **RELEASE** packages via GitHub Actions (`CI` workflow using `workflow_dispatch`).

## License and credits

All core driver architecture, donor patches, and testing infrastructure belong to the upstream **[b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe)** project. WhateverXe retains WhateverGreen's copyright notices and BSD-3-Clause license.
See [LICENSE.txt](LICENSE.txt). Lilu and MacKernelSDK are separate dependencies.

Thanks to [JulioNectar/XPS13Plus](https://github.com/JulioNectar/Hackintosh-XPS13Plus-IrisXe-Tahoe) for sharing its Xe graphics work. Its compiler adapter and LLVM bridge informed the OS-native AIR conversion used in WhateverXe Graphics.

Internal-panel work also draws on [WhateverXe-RaptorLakeP](https://github.com/samranahmad09/WhateverXe-RaptorLakeP), [X1Carbon-G11](https://github.com/dssoftx/Hackintosh-X1Carbon-G11-IrisXe-Tahoe), XPS13Plus and the [Linux i915 display sources](https://github.com/torvalds/linux/tree/v6.12/drivers/gpu/drm/i915/display) for hardware behavior and implementation comparisons.

eDP boot-handoff and startup corrections also reference the reports and patches from [ann0see](https://github.com/ann0see/WhateverXe/tree/522c0a1bd60b9beac66e00dfd7414823680639dd), [belugaa-01](https://github.com/belugaa-01/WhateverXe-Patched), [Thatisjigen](https://github.com/Thatisjigen/WhateverXe), and [zsz-of](https://github.com/zsz-of/WhateverXe).

The optional MiniBook X 60 Hz panel timing also draws on the [minibookx-ctl display guide](https://github.com/ishad0w/minibookx-ctl/blob/main/docs/guide/display.md).

Display wake rearming and GGTT restoration were informed by [jkbuha/WhateverXe](https://github.com/jkbuha/WhateverXe). The AUX brightness investigation also referenced [JulioNectar](https://github.com/JulioNectar/Hackintosh-XPS13Plus-IrisXe-Tahoe); the VESA implementation uses protocol facts from Linux DRM, without copying NootedGreen code.
