# macOS 15 Sequoia boot and graphics research

This is a hardware-specific summary of upstream guidance, not a tested EFI or
installation recipe. This repository does not include an EFI, OpenCore
configuration, kexts, macOS installer, or modified NullMoth binaries. The
HP Victus fb3118AX / Ryzen 7 7445HS / Radeon 740M / RTX 4050 combination has
not been validated here. Upstream support tables are not proof that this
laptop's firmware, PCI IDs, display wiring, or panel will work.

## Plan the display route first

On a MUX-less laptop, the internal panel is physically connected to the
integrated GPU. NullMoth can render on a supported NVIDIA GPU, but the
NVIDIA-rendered frames need a separate route to the panel. PrimeBridge is one
such bridge; NullMoth also documents an experimental hybrid mode for AMD iGPUs.
These are alternative integration paths, not instructions to install both
bridges together. Choose a path using its current upstream guide and do not
combine their kexts or boot arguments.

Before attempting either path:

- Confirm that Sequoia boots normally on this machine with a known-good
  OpenCore setup and AMD kernel patches. USB mapping and basic panel display
  should work first. This repository does not provide those files; see the
  [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/)
  and its [AMD patches guide](https://dortania.github.io/AMD-OSX/).
- Record the actual PCI vendor/device IDs for both GPUs and check them against
  the [PrimeBridge supported iGPU list](https://github.com/myvoow/PrimeBridge/blob/main/docs/compatibility.md)
  and [NullMoth card support](https://github.com/nullmoth/nvidia-macos-driver/blob/main/docs/CARD-SUPPORT.md).
  The PrimeBridge list includes Radeon 740M-family IDs, including `1002:15bf`,
  but only ID `1002:1681` is listed as laptop-tested in its current guide.
  NullMoth's device table likewise does not mean every card/laptop has been
  physically validated.
- Verify the internal panel is wired to the iGPU and identify an HDMI port
  wired to the NVIDIA GPU. PrimeBridge requires that NVIDIA-connected HDMI
  output and, for its forced-display mode, it must be unplugged at boot;
  DisplayPort/USB-C should not be assumed equivalent.
- Keep firmware defaults that leave the iGPU's UEFI GOP framebuffer active.
  PrimeBridge requires a 32-bit framebuffer within the iGPU BAR0. Its installer
  checks this requirement. If firmware offers a primary-display setting,
  upstream NullMoth's AMD hybrid guide says to select the iGPU.
- Back up the working EFI and test changes from a USB OpenCore drive before
  changing the internal boot setup. Keep a working recovery route and an
  external display available.

## Stage 1: get NullMoth working on the NVIDIA GPU

Follow the current [NullMoth installation guide](https://github.com/nullmoth/nvidia-macos-driver)
for the exact release and macOS version. The upstream project recommends its
1401 app for most installs; its manual package does not configure OpenCore.
Install NullMoth first and verify it independently with a display connected to
the NVIDIA GPU. Do not proceed to a panel bridge until the NVIDIA driver
successfully produces an accelerated desktop on that external display.

For manual OpenCore configuration, NullMoth's current guide calls out these
important points; values can change between releases, so use the matching
release guide rather than copying an old config:

- The current upstream manual setup lists `csr-active-config` as Data
  `<430A0000>` and these boot arguments:
  `nvfb=1 nvaccel=1 nvfbheads=4 -nvkmsnosmooth amfi_get_out_of_my_way=0x1 amfi=0x80 ipc_control_port_options=0`.
  Merge them with (do not overwrite) the working AMD boot arguments, and add
  each NVRAM key you set to `NVRAM > Delete` as NullMoth documents.
- Set `Misc > Security > SecureBootModel` to `Disabled`, and include enabled
  `Lilu.kext` and `AMFIPass.kext` entries as documented upstream.
- Do not hide the NVIDIA GPU with `nv_disable=1` or `-wegnoegpu`. Do not add
  WhateverGreen NVIDIA patches or `agdpmod=pikera` for this setup.
- Do not inject NullMoth's installed kexts a second time from `EFI/OC/Kexts`.
  The upstream driver installs them in macOS and loads them through the
  Auxiliary Kernel Collection.
- Preserve the machine's existing GPU BAR settings; do not copy
  `ResizeGpuBars` or `ResizeAppleGpuBars` values from another computer.
  NullMoth's installer guide also documents Above 4G Decoding enabled and CSM
  disabled. Make firmware/config changes only as described for the selected
  driver release.
- If WhateverGreen is present for the iGPU, NullMoth documents `gfxrst=4` to
  avoid a boot-framebuffer copy panic when the NVIDIA display opens.
- Approve requested system software in macOS Privacy & Security, then restart
  as instructed. A logout is not enough to load the driver.

NullMoth's current guide is for x86_64 macOS 15.5 or later; verify the exact
minimum macOS release and supported GPU list against the version being
installed.

## Stage 2: select and configure one panel bridge

### PrimeBridge route

Read the [PrimeBridge install guide](https://github.com/myvoow/PrimeBridge/blob/main/docs/install.md),
[how it works](https://github.com/myvoow/PrimeBridge/blob/main/docs/how-it-works.md),
and [troubleshooting guide](https://github.com/myvoow/PrimeBridge/blob/main/docs/troubleshooting.md)
before installing. Its published prerequisites include a normally booting
macOS 15 system, a working NullMoth NVIDIA desktop, a supported AMD iGPU,
the NVIDIA-wired HDMI output, OpenCore with `Misc > Security > Vault` set to
`Optional`, Xcode Command Line Tools, and a suitable firmware GOP framebuffer.
Confirm the current release's requirements; the project installs a kernel
extension and writes to iGPU memory.

Run the upstream `install.sh --dry-run` first and inspect its detection. The
PrimeBridge installer builds the version-matched patched NullMoth
`NVRMFB`/`NVAccel` kexts and PrimeBridge, backs up the OpenCore configuration,
and applies its own required boot arguments and kernel-patch changes. Do not
manually layer a second set of bridge arguments over what the installer
manages. In the current install guide, the PrimeBridge path adds
`nvfbforce=1`, `nvcursor=0`, and `-nvrmnoflip` alongside NullMoth's
`nvfb=1 nvaccel=1`; it also disables AMD Vanilla's `Fix PAT` patch, which
otherwise makes framebuffer writes slow. With WhateverGreen, it documents
`gfxrst=4`. Re-check these details in the version-specific upstream guide.

After installation, follow its prompt to approve extensions, boot with no
monitor connected to the NVIDIA HDMI port, and use `./doctor.sh` to verify
the mode and logs. A black internal display has the documented escape hatch
`-primeoff`; see the upstream rollback steps before editing boot arguments.
After a NullMoth update, the patched kexts may need to be rebuilt by running
the matching PrimeBridge installer again.

### NullMoth experimental hybrid route

NullMoth's [hybrid laptop guide](https://github.com/nullmoth/nvidia-macos-driver/blob/main/docs/HYBRID-LAPTOPS.md)
documents an experimental route using its optional `NMGopFB.kext` for AMD
firmware framebuffers. The guide currently says the route is unproven on
laptops. It must not be treated as a tested substitute for PrimeBridge on
this Victus. Follow its supported-IDs table, install steps, and recovery
arguments exactly for the driver version being used; its documented switch is
`nmhybrid=1`, with `-nmgopfboff` as a one-boot disable option. Do not mix this
route with PrimeBridge. The current AMD hybrid guide also calls out disabling
the AMD Vanilla `Fix PAT` patch for write-combined framebuffer performance;
test the change from a USB EFI and follow that guide for its exact settings.

## Boot checks and recovery

- Start with a known-good USB EFI, verbose boot, and a backup of the original
  OpenCore configuration. Change one layer at a time: normal macOS boot,
  NullMoth on an NVIDIA-connected display, then the selected panel bridge.
- For PrimeBridge, use its `doctor.sh` and `/var/log/PrimeBridge.log` as
  documented upstream. For NullMoth, use the matching 1401 diagnostics and
  troubleshooting guide. Record macOS, driver/bridge versions, PCI IDs,
  firmware display wiring, and logs when reporting failures.
- Keep the working OpenCore USB and external monitor available until repeated
  cold boots and restart behavior have been checked. Sleep/wake, battery
  impact, tearing, refresh-rate behavior, and panel controls may be limited or
  untested; consult each project's current known-limitations list.
- To roll back, use the selected project's uninstall/recovery instructions.
  Do not remove or replace kexts by hand based on this summary.

## Upstream references

- [NullMoth NVIDIA macOS driver](https://github.com/nullmoth/nvidia-macos-driver) —
  install, OpenCore requirements, GPU support, troubleshooting, and hybrid
  laptop guidance.
- [PrimeBridge](https://github.com/myvoow/PrimeBridge) — install,
  compatibility, troubleshooting, operation, and license details.
- [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/)
  and [AMD OSX](https://dortania.github.io/AMD-OSX/) — baseline OpenCore and
  AMD kernel-patch guidance.

NullMoth and PrimeBridge are independent third-party projects. This repository
does not include or modify their software. Respect the license attached to the
specific versions and components you use; review upstream notices because
licenses may differ between releases or subcomponents.
