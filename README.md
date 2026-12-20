# dArkOSen Boot Files for BattleXP G350

Working boot partition files to run [dArkOSen-R36S](https://github.com/djparentx/dArkOSen-R36S) on the **BattleXP G350** (640x480).

## Included Files

- `boot.ini` — U-Boot boot configuration for the BattleXP G350
- `rk3326-g350-linux.dtb` — Main Linux DTB (90,306 bytes, `rockchip,rk3326-odroidgo3-linux`, model `BatleXP G-G-G-G350!`; identical to `rk3326-g350-host.dtb`)
- `rg351mp-uboot.dtb` — U-Boot DTB required by dArkOSen U-Boot (59,606 bytes, `rockchip,rk3326-g350-linux`)

### Optional USB Host / Peripheral DTBs (for custom toggle script)

- `rk3326-g350-host.dtb` — Original DTB in USB **host** mode (standard OTG/controller/Wi-Fi dongle behavior).
- `rk3326-g350-peripheral.dtb` — Optional DTB in USB **peripheral** (gadget) mode so you can connect the console directly to a PC over **SSH using a USB cable** (paired with a custom script that swaps `rk3326-g350-linux.dtb` between host and peripheral states).

## Changes vs. Standard dArkOSen Boot Partition

1. **`initrd_loadaddr` address:**
   - Standard dArkOSen `boot.ini`: `setenv initrd_loadaddr "0x01100000"`
   - BattleXP G350 `boot.ini`: `setenv initrd_loadaddr "0x04000000"`
2. **Kernel DTB:**
   - Loads `rk3326-g350-linux.dtb` instead of `rk3326-r36s-linux.dtb` / `rk3326-r36h-linux.dtb`.
3. **Bootargs (no OC flags yet):**
   - Omits `max_cpufreq=1512 boot_cpufreq=1296` because the stock `rk3326-g350-linux.dtb` has not been patched with dArkOSen's overclock OPP/voltage table.

## Drop-in Usage (Manual)

1. Flash dArkOSen to your SD card.
2. Copy `boot.ini`, `rk3326-g350-linux.dtb`, and `rg351mp-uboot.dtb` to the root of the `BOOT` partition (replacing existing files).
3. Insert the SD card into the BattleXP G350 and boot.

## Notes for dArkOSen Model Selector Integration

To add BattleXP G350 to dArkOSen's `SELECT MODEL` tool:
- Place `boot.ini`, `rg351mp-uboot.dtb`, and `rk3326-g350-linux.dtb` inside `boot/dtb/r36s/BattleXP-G350/`.
- Add the device entry to `boot/dtb/r36_devices.ini` with `variant = r36s` and `alsa_path = SPK_HP`.
- `select_device.ps1` / `select_device_OSX.sh` will automatically copy the `boot/dtb/640` boot logos (`logo.bmp` and `low_battery.bmp`).
