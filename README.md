# OpenCore for HP Victus fb3118AX

This repository is intended to document community research into running macOS
15 Sequoia on the HP Victus fb3118AX with an AMD Ryzen 7 7445HS, Radeon 740M
iGPU, and NVIDIA GeForce RTX 4050 in its muxless graphics configuration.

## Graphics goal

The target setup is to investigate using the NVIDIA GPU with
[NullMoth](https://github.com/nullmoth/nvidia-macos-driver) while routing the
display output through the iGPU. The Radeon 740M is not expected to provide
graphics acceleration. This is a research goal, not a claim that this hardware
combination currently boots or that either GPU/display path is verified.

NullMoth is a third-party project; review its documentation, compatibility
notes, and risks before attempting to use it.

## Repository status

This repository currently contains only this README and the license. It does
not yet include an EFI folder, OpenCore configuration, kexts, or installation
instructions. No working boot configuration or hardware validation is being
claimed.
