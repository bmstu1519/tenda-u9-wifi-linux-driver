# Tenda U9 / U10 / U11 Wi-Fi Driver for Linux (RTL8821CU) — Ubuntu, Debian, Arch, Manjaro

> **Summary (TL;DR):** Step-by-step installation guide for USB Wi-Fi adapters based on the **Realtek RTL8821CU** chipset (`USB ID 0bda:c811`), including **Tenda U9**, **Tenda U10**, and **Tenda U11 (AC650)**. On Linux (Ubuntu 24.04/26.04, Debian, Linux Mint, Arch Linux, Manjaro), these adapters often boot in virtual CD-ROM mode (`0bda:1a2b`) and require `usb-modeswitch` along with compiling the `8821cu` kernel module via DKMS or `make`.

---

## Supported Wi-Fi Adapters (Realtek RTL8821CU)

This guide works with any dual-band AC600/AC650 USB Wi-Fi adapter powered by the **Realtek RTL8821CU** chipset:

| Brand & Model | Standard | Chipset | Notes |
| :--- | :--- | :--- | :--- |
| **Tenda U9** | AC650 | Realtek RTL8821CU | Nano adapter (primary tested model) |
| **Tenda U10** | AC650 | Realtek RTL8821CU | High-gain external antenna version of U9 |
| **Tenda U11** | AC650 | Realtek RTL8821CU | Supported on RTL8821CU revisions *(older RTL8811AU revisions require `rtl8812au`)* |
| **TP-Link Archer T2U Plus** | AC600 | Realtek RTL8821CU | Fully compatible (`0bda:c811` / `2357:0120`) |
| **D-Link DWA-171 (Rev C)** | AC600 | Realtek RTL8821CU | Hardware revision C only |
| **Generic / OEM AC600–AC650** | AC600/650 | Realtek RTL8821CU | Any unbranded dongle showing `0bda:c811` or `0bda:1a2b` in `lsusb` |

**Hardware Identifiers (`lsusb`):**
* **Wi-Fi Adapter Mode:** `0bda:c811` (`Realtek Semiconductor Corp. RTL8821CU 802.11ac WLAN Adapter`)
* **Default Storage / CD-ROM Mode:** `0bda:1a2b` (`Realtek Semiconductor Corp. Disk Mode`)

---

## Distribution Compatibility

| Distribution | Tested Kernels | Installation Method | Required Packages |
| :--- | :--- | :--- | :--- |
| **Ubuntu / Debian / Linux Mint** | `5.15` – `6.x` | DKMS (`dkms-install.sh`) | `build-essential`, `git`, `dkms`, `usb-modeswitch` |
| **Arch Linux / Manjaro** | `6.1` – `6.x` | `make` or DKMS | `base-devel`, `git`, `linux-headers`, `usb_modeswitch` |

---

## How to Install on Ubuntu, Debian, and Linux Mint (APT)

Install the build dependencies and `usb-modeswitch`, clone the `rtl8821CU` repository, and compile the module via DKMS (so it automatically rebuilds after kernel updates):

```bash
sudo apt update
sudo apt install -y build-essential git dkms usb-modeswitch
git clone https://github.com/brektrou/rtl8821CU.git
cd rtl8821CU
chmod +x dkms-install.sh
sudo ./dkms-install.sh
sudo modprobe 8821cu
```

After running `sudo modprobe 8821cu`, unplug and replug your Wi-Fi adapter. Available Wi-Fi networks should appear immediately.

---

## How to Install on Arch Linux and Manjaro (Pacman)

### Step 1: Check your kernel version and install matching headers
Before compiling the driver, verify your active kernel version so you install the exact matching headers package:

```bash
uname -r
pacman -Q | grep headers
```

Look at the first two digits of the `uname -r` output (for example, `6.12.4-1-MANJARO` → `6.12` or `6.6.x` → `6.6`). Install `base-devel`, `git`, `usb_modeswitch`, and the corresponding headers (on Manjaro, select the matching `linuxXX-headers` option when prompted):

```bash
sudo pacman -S --needed base-devel git linux-headers usb_modeswitch
```

*(Optional: If you want automatic rebuilds after kernel updates, also install `dkms` via `sudo pacman -S dkms`. Reference: [Manjaro Kernel Headers Installation Guide](https://linuxconfig.org/manjaro-linux-kernel-headers-installation)).*

If your kernel was upgraded during this step, reboot before compiling:
```bash
sudo reboot
```

### Step 2: Build and install the RTL8821CU driver via Makefile
Clone the driver repository, build the module, install it, and reboot:

```bash
git clone https://github.com/brektrou/rtl8821CU.git
cd rtl8821CU
make
sudo make install
sudo reboot
```

*(Alternative: Instead of `make`, you can install via DKMS on Arch/Manjaro using `chmod +x dkms-install.sh && sudo ./dkms-install.sh`).*

---

## Troubleshooting

### 1. Adapter is detected as a USB drive / CD-ROM (`0bda:1a2b`) instead of Wi-Fi
Tenda U9/U10/U11 and other RTL8821CU adapters contain built-in flash memory with Windows drivers. If `lsusb` shows `0bda:1a2b`, Linux is mounting it as storage.
* **Fix:** Ensure `usb-modeswitch` (Ubuntu/Debian) or `usb_modeswitch` (Arch/Manjaro) is installed, then unplug and reinsert the adapter. You can also trigger the switch manually:
  ```bash
  sudo usb_modeswitch -KW -v 0bda -p 1a2b
  ```

### 2. Conflict with the built-in Linux kernel driver (`rtw88_8821cu`)
Linux kernels `6.2` and newer include an experimental in-tree driver (`rtw88_8821cu`). On some systems, it causes slow speeds or random disconnects and conflicts with the custom `8821cu` module.
* **Fix:** Blacklist the built-in module so the system uses the newly compiled `8821cu` driver:
  ```bash
  echo "blacklist rtw88_8821cu" | sudo tee /etc/modprobe.d/blacklist-rtw88.conf
  sudo reboot
  ```

### 3. Verify that the driver is loaded properly
Run the following commands to confirm the adapter is recognized and the module is active:
```bash
lsusb | grep 0bda
lsmod | grep 8821cu
```
