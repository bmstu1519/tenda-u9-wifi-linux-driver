# Tenda U9 Wi-Fi Driver for Linux (Ubuntu, Debian, Arch, Manjaro)

Step-by-step installation guide for the **Tenda U9 AC650** dual-band USB Wi-Fi adapter driver on Linux. 

The Tenda U9 adapter uses the **Realtek RTL8821CU** chipset (USB ID `0bda:c811` or `0bda:1a2b`).

---

## 1. Install Tenda U9 Driver on Ubuntu / Debian / Linux Mint (APT)

Install the required build tools and DKMS, clone the `rtl8821CU` repository, and load the kernel module:

```bash
sudo apt update
sudo apt install -y build-essential git dkms
git clone [https://github.com/brektrou/rtl8821CU.git](https://github.com/brektrou/rtl8821CU.git)
cd rtl8821CU
chmod +x dkms-install.sh
sudo ./dkms-install.sh
sudo modprobe 8821cu
```

---

## 2. Install Tenda U9 Driver on Arch Linux / Manjaro (Pacman)

### Step 1: Check your kernel version and install headers
Before building the driver, you must install the kernel headers matching your active kernel version:

```bash
uname -r
pacman -Q | grep headers
```

Look at the first two digits of `uname -r` output (for example, `5.8.18-1-MANJARO` → `5.8` or `6.6.x` → `6.6`). Install `base-devel`, `git`, and the corresponding `linux-headers` package (on Manjaro, select the matching `linuxXX-headers` option from the list):

```bash
sudo pacman -S --needed base-devel git linux-headers
```
*(Optional: If you want the driver to rebuild automatically after kernel updates, also install `dkms` via `sudo pacman -S dkms`. Reference: [Manjaro Kernel Headers Installation](https://linuxconfig.org/manjaro-linux-kernel-headers-installation)).*

Reboot if you updated your kernel along with the headers:
```bash
sudo reboot
```

### Step 2: Build and install the driver (via Makefile)
Clone the driver repository, compile it, and reboot to load the module:

```bash
git clone [https://github.com/brektrou/rtl8821CU.git](https://github.com/brektrou/rtl8821CU.git)
cd rtl8821CU
make
sudo make install
sudo reboot
```

*(Alternative: You can also install via DKMS on Arch/Manjaro by running `chmod +x dkms-install.sh && sudo ./dkms-install.sh` instead of `make`).*

---

## Troubleshooting

* **Tenda U9 is detected as a USB CD-ROM (`0bda:1a2b`) instead of Wi-Fi:**
  The adapter has built-in flash storage with Windows drivers. Install `usb-modeswitch` and replug the adapter to switch it into Wi-Fi mode:
  ```bash
  sudo apt install usb-modeswitch   # Ubuntu / Debian
  sudo pacman -S usb_modeswitch     # Arch / Manjaro
  ```
* **Check if the adapter is recognized:**
  Run `lsusb` in the terminal. You should see `Realtek Semiconductor Corp. RTL8821CU 802.11ac WLAN Adapter`.
