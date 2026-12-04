# elfinOS &nbsp; [![bluebuild build badge](https://github.com/syswraith/elfinos/actions/workflows/build.yml/badge.svg)](https://github.com/syswraith/elfinos/actions/workflows/build.yml)


## Installation

> [!WARNING]  
> [This is an experimental feature](https://www.fedoraproject.org/wiki/Changes/OstreeNativeContainerStable), try at your own discretion.

To switch an existing atomic Fedora (`bootc`) installation to the latest build:

1. Switch to the unsigned image first to install the proper signing keys and container policies:
   ```bash
   sudo bootc switch ghcr.io/syswraith/elfinos:latest
