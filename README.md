# AIC8800D80 Auto-Installer for Arch Linux

> **CREDITS**
>
> This project complements the original driver created by **[@shenmintao](https://github.com/shenmintao)**.
>
> **Original driver:** [shenmintao/aic8800d80](https://github.com/shenmintao/aic8800d80)
> **Creator profile:** https://github.com/shenmintao
>
> This project was built entirely with **[Claude Code](https://claude.com/product/claude-code)** by Anthropic. Credits to Claude as well.

---

## Overview

A complementary installer for the **LUKTON AIC8800D80** USB Wi-Fi adapter driver.

Normally, the driver must be rebuilt and reinstalled by hand after every kernel update. This project installs the driver as a **DKMS package**, so pacman rebuilds it **automatically** whenever a kernel is installed or updated.

## Compatibility

**Arch Linux only.** Requires `pacman`.

## Requirements

- Arch Linux
- LUKTON AIC8800D80 adapter (USB ID `368b:8d81`)
- `git`
- A user with `sudo` access (the password is requested when needed)

`base-devel`, `dkms` and the kernel headers are installed by `make dep-install`.

## Installation

Run as a **normal user**, without `sudo`.

**1. Download the project**

```bash
git clone https://github.com/felipedavevavitor-collab/AIC8800D80-Auto-Installer-for-Arch-Linux.git
cd AIC8800D80-Auto-Installer-for-Arch-Linux
```

**2. Install the dependencies**

```bash
make dep-install
```

**3. Install the driver**

```bash
make install
```

**4. Reconnect the adapter or reboot**

**5. Check the installation (optional)**

```bash
make status
```

## Commands

| Command | Description |
| --- | --- |
| `make dep-install` | Installs `base-devel`, `dkms` and the headers of every installed kernel |
| `make install` | Removes old manual installs, builds and installs the package |
| `make status` | Shows which kernels have the driver built |
| `make uninstall` | Removes the package, modules, firmware and udev rules |

Use `YES=1` to answer "yes" to every prompt: `make install YES=1`.

## How it works

The `aic8800d80-local-dkms` package installs the driver source, the firmware, the udev rule and the `usb_modeswitch` config. The pacman hooks shipped with `dkms` then rebuild the driver every time a kernel with headers is installed or updated, and remove the module when a kernel is removed. This works for `linux`, `linux-lts`, `linux-zen` and others.

Offline installation is supported: if pacman cannot reach the repositories, `make dep-install` falls back to the `dkms` package in `arch-dkms/offline/`. The kernel headers must already be installed in that case.

**Recommended:** keep `linux-lts` and `linux-lts-headers` installed as a fallback kernel.

## Issues

Found a bug? Open an [issue](../../issues).

## License

Add
