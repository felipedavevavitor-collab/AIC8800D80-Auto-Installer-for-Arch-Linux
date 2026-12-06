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

A complementary script for the **LUKTON AIC8800D80** network adapter driver.

The driver must be rebuilt and reinstalled manually after every kernel update. This project removes that step: it **detects kernel updates through pacman** and **automatically repeats the installation process**.

## Compatibility

**Arch Linux only.** Requires `pacman`.

## Features

- Automated driver installation
- Kernel update detection via pacman
- Automatic driver rebuild after each kernel update

## Requirements

- Arch Linux
- LUKTON AIC8800D80 adapter
- `base-devel` and your kernel headers (e.g. `linux-headers`)
- Root access (`sudo`)

## Installation

**1. Download the project**

Click the green **Code** button at the top of this page, then **Download ZIP**.

**2. Extract the ZIP file**

Extract it with your file manager (right click, then Extract), or in the terminal:

```bash
unzip AIC8800D80-Auto-Installer-for-Arch-Linux-main.zip
```

**3. Open a terminal and enter the extracted folder**

```bash
cd AIC8800D80-Auto-Installer-for-Arch-Linux-main
```

Adjust the path if the folder is not in your current directory (for example, `cd ~/Downloads/AIC8800D80-Auto-Installer-for-Arch-Linux-main`).

**4. Install the dependencies**

```bash
sudo make dep-install
```

**5. Install the driver**

```bash
sudo make install
```

**6. Check the installation (optional)**

```bash
sudo make status
```

## How it works

1. `make dep-install` installs the required dependencies.
2. `make install` installs the driver and registers a pacman hook that watches for kernel updates.
3. After each kernel update, the driver is rebuilt and reinstalled automatically for the new kernel.

## Issues

Found a bug? Open an [issue](../../issues).

## License

Add your license here. See also the [original driver's license](https://github.com/shenmintao/aic8800d80).
