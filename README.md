# elfinOS &nbsp; [![bluebuild build badge](https://github.com/syswraith/elfinos/actions/workflows/build.yml/badge.svg)](https://github.com/syswraith/elfinos/actions/workflows/build.yml)

A minimal, atomic Fedora-based Sway desktop image built with [BlueBuild](https://blue-build.org/) on top of `fedora-base-nvidia-open`, tailored for modern NVIDIA GPUs (RTX 40-series) and managed alongside [syswraith/dots](https://github.com/syswraith/dots).

## Features

- **Base Image:** `ghcr.io/blue-build/base-images/fedora-base-nvidia-open:latest` (no pre-installed desktop environment bloat, includes proprietary NVIDIA open kernel modules, CUDA userspace libraries, PipeWire, and multimedia codecs).
- **Window Manager & Wayland Stack:** `sway`, `waybar`, `fuzzel`, `mako`, `wlogout`, `swaylock`, `swayidle`, `swaybg`, `grim`, `slurp`, and `wl-clipboard`.
- **Login Manager:** `greetd` + `tuigreet` configured to launch `sway --unsupported-gpu`.
- **Dotfile Workflow:** Ships with `git` and GNU `stow` ready to symlink user configurations post-install.

## Installation

> [!WARNING]  
> [This is an experimental feature](https://www.fedoraproject.org/wiki/Changes/OstreeNativeContainerStable), try at your own discretion.

To switch an existing atomic Fedora (`bootc`) installation to the latest build:

1. Switch to the unsigned image first to install the proper signing keys and container policies:
   ```bash
   sudo bootc switch ghcr.io/syswraith/elfinos:latest
