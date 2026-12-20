# OpenCore for HP Victus fb3118AX

This repository is intended to document community research into running macOS
15 Sequoia on the HP Victus fb3118AX with an AMD Ryzen 7 7445HS, Radeon 740M
iGPU, and NVIDIA GeForce RTX 4050 in its muxless graphics configuration.

## Graphics goal: PrimeBridge and NullMoth

On a MUX-less laptop, the internal panel is connected to the iGPU, so an
NVIDIA-rendered desktop needs a framebuffer bridge to reach the panel. The
research target is to use [NullMoth](https://github.com/nullmoth/nvidia-macos-driver)
for NVIDIA rendering together with
[PrimeBridge](https://github.com/myvoow/PrimeBridge), which bridges the
firmware framebuffer and uses patched NullMoth framebuffer/acceleration
kexts. This is not just an unmodified NullMoth installation.

PrimeBridge compatibility must be checked against the laptop's actual iGPU
PCI ID and the upstream [compatibility list](https://github.com/myvoow/PrimeBridge/blob/main/docs/compatibility.md);
its setup also has hardware and software prerequisites described in the
[upstream installation guide](https://github.com/myvoow/PrimeBridge/blob/main/docs/install.md).
The Radeon 740M is not expected to provide graphics acceleration. This remains
a research target, not a claim that this hardware combination currently boots
or that either GPU/display path is verified. PrimeBridge and NullMoth are
third-party projects; review their documentation, licenses, compatibility
notes, and risks before attempting to use them.

See the [Sequoia boot and graphics research guide](docs/BOOTING.md) for a
staged checklist, upstream OpenCore/driver prerequisites, recovery notes, and
references. It is documentation only, not a validated installation recipe.

## Repository status

This repository contains documentation and the license, and EFI folders and boot
status is confirmed to boot here on HP Victus fb3118ax AMD RYZEN 7445HS with Laptop RTX 4050.

## Author

Debayan Mitra
debayan.mitra999@gmail.com
