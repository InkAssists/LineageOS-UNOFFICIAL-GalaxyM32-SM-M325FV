# Install LineageOS 24.0 with OrangeFox — Galaxy M32 4G (SM-M325FV)

**This ROM ZIP is for EU SM-M325FV only.** The OrangeFox recovery is shared with SM-M325F (India), but the ROM ZIPs are not interchangeable. Both models can report `m32` in recovery. The tested Samsung firmware baseline is `M325FVXXSCDYD1`; do not downgrade to bypass bootloader rollback restrictions.

## 1. Back up and unlock

Back up your data off-device. Unlocking the bootloader and formatting data erase apps and internal storage. **Never relock the bootloader while custom firmware is installed.**

If still locked: in Samsung Android, enable Developer options by tapping **Build number** seven times, then enable **OEM unlocking**. Power off, hold **Volume Up + Volume Down**, and connect USB to a computer. On the warning screen, hold **Volume Up** to enter the bootloader unlock screen and follow the on-device confirmation. After the reset, let Samsung Android complete its initial boot and verify that the bootloader is unlocked before flashing recovery.

## 2. Install our OrangeFox port

Download [OrangeFox for Galaxy M32 4G](https://github.com/InkAssists/OrangeFox-GalaxyM32/releases/latest), verify its SHA-256, then follow the [OrangeFox installation guide](https://github.com/InkAssists/OrangeFox-GalaxyM32/blob/main/INSTALL.md). Flash it in Samsung Download Mode and boot directly into OrangeFox. Do not use TWRP, the older community OrangeFox build, a separate vbmeta disabler, or a multidisabler for this procedure.

## 3. Flash the one-time firmware images (dtbo and vbmeta)

`dtbo` and the top-level `vbmeta` sit in the eMMC region (WP groups 3-15,
24-128 MiB, alongside `nvram`-`btd`) that the bootloader power-on write-protects
(eMMC WP type 2) on every normal and recovery boot. Neither the recovery nor the
kernel can write there, so these two images are installed exactly once from
Samsung Download Mode (as a separate AP flash from OrangeFox):

1. Download `m32-download-mode-AP.tar` and its `.sha256sum` from the EU
   release assets and verify the SHA-256 on your computer. The archive contains
   `dtbo.img` and `vbmeta.img`.
2. Power off, then hold **Volume Up + Volume Down** and connect USB to enter
   Download Mode.
3. Flash the package, for example with Heimdall:
   `heimdall flash --DTBO dtbo.img --VBMETA vbmeta.img`
   or load the TAR in the AP slot of Odin.
4. Boot directly into OrangeFox (`Volume Up + Power`). Afterwards the OTA keeps
   both partitions in the exact state the ZIP expects; every later update
   installs from OrangeFox alone.

Skipping this step makes the ROM installer stop with `E3100: vbmeta readback
does not match the package image` - the ROM would install every other partition
and then abort, because `vbmeta` on the device would still be the old one.

## 4. Clean install (from stock or when the release notes require it)

1. Download the EU ROM ZIP and matching `.sha256sum` from the [latest EU release](https://github.com/InkAssists/LineageOS-UNOFFICIAL-GalaxyM32-SM-M325FV/releases/latest). Verify the SHA-256 on your computer and install [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools).
2. In OrangeFox, open **Wipe → Format Data** and type `yes`. A normal wipe is not the same as **Format Data**. This erases internal storage.
3. In OrangeFox, start **ADB Sideload**. On the computer, run `adb sideload <EU-ROM-filename.zip>`, replacing the placeholder with the downloaded ZIP's filename. Keep the ZIP on the computer; do not create `/data/local/tmp` or stage files on freshly formatted internal storage. Wait for OrangeFox itself to report success. The installer re-reads every
written partition and aborts on any mismatch (`E3100` for package images,
`E3101` for the logical partitions), so an error message means the flash
really did not complete. If installation fails, save the recovery log and stop; rebooting after a failed flash is not a rollback.
4. For optional Google Apps, follow the [GApps guide](GAPPS.md) **before** booting Android. Otherwise choose **Reboot → System**.
5. After setup, enable USB debugging if you want to verify the install. Run `adb shell getprop ro.build.version.incremental` and compare the result with the ID in the release notes.

## 5. Update an existing EU installation

Back up your data, check the target release notes, and make sure our current OrangeFox is installed. For a supported in-place update, reboot to OrangeFox and sideload the verified EU ZIP **without Format Data**. Stop if OrangeFox reports an error. The ROM ZIP does not replace your installed recovery. An in-place reinstall of the same build was checked for data retention; upgrades from every older build and GApps preservation were not individually validated.
