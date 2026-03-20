# OpenWRT on Banana Pi BPI-R4 Lite

A step-by-step guide to installing OpenWRT on the Banana Pi BPI-R4 Lite, including flashing the eMMC and enabling the WiFi 7 module.

---

## Table of Contents

1. [Hardware](#hardware)
2. [Preparation](#preparation)
3. [WiFi 7 Antenna Layout](#wifi-7-antenna-layout)
4. [Flashing OpenWRT to eMMC](#flashing-openwrt-to-emmc)
   - [Configure minicom](#configure-minicom)
   - [Enter the debug console](#enter-the-debug-console)
   - [Install the bootloader](#install-the-bootloader)
   - [Flash eMMC images](#flash-emmc-images)
   - [Reboot into eMMC](#reboot-into-emmc)
5. [Enable the WiFi Module](#enable-the-wifi-module)

---

## Hardware

| Component | Details |
|-----------|---------|
| Board | Banana Pi BPI-R4 Lite — MediaTek MT7987A, 2 GB DDR4, 8 GB eMMC, 256 MB SPI-NAND |
| Case | Aluminum Case for Banana Pi BPI-R4 Lite |
| WiFi module | BPI-R4-NIC-BE14 — MediaTek MT7995AV, 6 antennas (WiFi 7 / tri-band) |
| Power supply | 12 V / 10 A |
| Storage (initial boot) | microSD card |
| Cable (eMMC flashing) | USB-C cable |

---

## Preparation

1. Assemble the board and seat the WiFi 7 module.
2. Connect all antenna cables.
3. Enclose the board in the case.

---

## WiFi 7 Antenna Layout

Most cases have mounting holes for antennas on each side — typically 3 at the front, 3 at the back, and 4 on each side.

Antenna placement is critical for optimal tri-band performance. The WiFi 7 module exposes 6 antenna pins (3 per side):

| Label | Band | Count |
|-------|------|-------|
| `6G` | 6 GHz | 3 |
| `2/5G` | 2.4 GHz + 5 GHz | 2 |
| `5G` | 5 GHz only | 1 |

> **Note:** Lower frequencies have longer wavelengths and require greater spacing between antennas.

### Recommended Layout

- **6 GHz antennas (×3):** mount on either the left or right side, angled at 45°
- **2.4/5 GHz antennas (×2):** mount on the opposite side, angled at 90°
- **5 GHz antenna (×1):** mount on the back (or front), centred, pointing straight up

---

## Flashing OpenWRT to eMMC

### Step 1 — Prepare the SD card

1. Download the OpenWRT SD card image from the firmware selector:
   [firmware-selector.openwrt.org — BPI-R4 Lite](https://firmware-selector.openwrt.org/?version=25.12.0&target=mediatek%2Ffilogic&id=bananapi_bpi-r4-lite)
2. Flash the image to a microSD card.
3. Set the mini-switches to `0000`.
4. Insert the SD card into the board.

---

### Configure minicom

minicom is used to access the serial debug console on the board.

1. Install minicom (macOS example):
   ```
   brew install minicom
   ```
2. Connect a USB-C cable from your computer to the port labelled **"Debug Console"** on the board.
3. Identify the serial device — it will appear as something like `/dev/cu.usbmodem00001`.
   > **Note:** If you see `/dev/cu.debug-console`, that is **not** the Banana Pi's serial console — ignore it.
4. Open the minicom configuration menu:
   ```
   minicom -s
   ```
5. In the menu:
   - Select **Serial Port Setup**
   - Press `A` → set **Serial Device** to the correct `/dev/…` path
   - Press **Enter**, then select **Bps/Par/Bits**
   - Set speed to `115200`
   - Set stop bits to `8-N-1`
   - Press **Esc** to return to the main menu
   - Select **Save setup as dfl**
   - Select **Exit from Minicom**

---

### Enter the Debug Console

1. Start minicom:
   ```
   minicom
   ```
2. Power on the Banana Pi board.
3. After a few seconds the boot output will appear in minicom.
4. Press **Enter** once or twice — the root shell prompt (`root@OpenWrt:~#`) should appear.

---

### Install the Bootloader

1. Power the Banana Pi off and back on while minicom is connected.
2. When the **U-Boot menu** appears, select:
   > `Install bootloader, recovery and production to NAND.`
   and press **Enter**. This takes a few seconds.
3. When complete, power off the router.
4. Remove the SD card.
5. Set the mini-switches to `1001` — this boots from NAND and also enables the eMMC.
6. Power on the router and let it boot from NAND into OpenWRT.

---

### Flash eMMC Images

#### Prerequisites

- Connect a network cable with an active Internet connection to the **WAN** port.
- Confirm you have a root shell prompt.

#### Download the eMMC image files

```shell
wget -O bpi-r4-lite-emmc-preloader.bin https://downloads.openwrt.org/releases/25.12.0/targets/mediatek/filogic/openwrt-25.12.0-mediatek-filogic-bananapi_bpi-r4-lite-emmc-preloader.bin
wget -O bpi-r4-lite-emmc-bl31-uboot.fip https://downloads.openwrt.org/releases/25.12.0/targets/mediatek/filogic/openwrt-25.12.0-mediatek-filogic-bananapi_bpi-r4-lite-emmc-bl31-uboot.fip
wget -O bpi-r4-lite-squashfs-sysupgrade.itb https://downloads.openwrt.org/releases/25.12.0/targets/mediatek/filogic/openwrt-25.12.0-mediatek-filogic-bananapi_bpi-r4-lite-squashfs-sysupgrade.itb
```

#### Wipe the eMMC

> ⚠️ **This step is critical.** Skipping it can cause the flash to fail.

```shell
dd if=/dev/zero of=/dev/mmcblk0 bs=1M count=100 conv=fsync
```

#### Flash the Preloader (BL2)

```shell
# Disable write protection on the boot partition
echo 0 > /sys/block/mmcblk0boot0/force_ro

# Write the preloader
dd if=bpi-r4-lite-emmc-preloader.bin of=/dev/mmcblk0boot0
```

#### Create the Partition Layout

```shell
# Install parted
apk update
apk add parted

# Create a new GPT table
parted /dev/mmcblk0 mklabel gpt

# Create the fip partition (standard offset is 2MB to 6MB)
parted /dev/mmcblk0 mkpart fip 2MiB 6MiB

# (Optional) Create the main system partition
parted /dev/mmcblk0 mkpart production 6MiB 100%
```

#### Flash the U-Boot (FIP)

```shell
dd if=bpi-r4-lite-emmc-bl31-uboot.fip of=/dev/mmcblk0p1 conv=fsync
```

#### Flash the OpenWRT System Image

```shell
dd if=bpi-r4-lite-squashfs-sysupgrade.itb of=/dev/mmcblk0p2 conv=fsync
```

---

### Reboot into eMMC

1. Halt the system:
   ```
   halt
   ```
2. Power off the router.
3. Set the micro-switches to `1101`.
4. Power on the router — it should enter the U-Boot menu.
5. Select the first option (or wait for the timeout).
6. OpenWRT will boot from eMMC.

---

## Enable the WiFi Module

OpenWRT 25.12.0 does not automatically detect the BPI-R4-NIC-BE14 WiFi 7 module. Follow the steps below to enable it.

**Before starting:**
- Ensure the router has an active Internet connection on the **WAN** port.
- Connect a computer to the **LAN1** port.

### Step 1 — Update the system

```shell
apk update
apk upgrade
reboot
```

### Step 2 — Check whether the WiFi menu is already available

1. On the connected computer, open `http://192.168.1.1` in a browser.
2. Log in as `root` with no password.

> ⚠️ **Set a strong root password immediately after logging in.**

3. Open the **Network** menu and check for a **Wireless** sub-menu.
   - **If Wireless is present** — the module is already recognised; skip to the next major section.
   - **If Wireless is absent** — continue with the steps below.

### Step 3 — Install the missing kernel modules

```shell
apk update
apk del wpad-basic-mbedtls wpad-mini
apk add kmod-mt7996-firmware kmod-mt7996-233-firmware kmod-mt7996e wpad-openssl

# Restart the system to load kernel modules and firmware
reboot
```

After rebooting, return to `http://192.168.1.1` — the **Wireless** menu should now be available under **Network**.
