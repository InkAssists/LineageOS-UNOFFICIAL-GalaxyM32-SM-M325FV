# Optional Google Apps (GApps)

LineageOS works without Google Apps. The ROM ZIP does not include them. If you want the Play Store and Google Play services, use **MindTheGapps for Android 17, ARM64** with LineageOS 24.0 on the Galaxy M32.

- [Download MindTheGapps 17.0.0 ARM64 and its SHA-256 checksum](https://github.com/MindTheGapps/17.0.0-arm64/releases/latest)
- [LineageOS Wiki: Google Apps](https://wiki.lineageos.org/gapps/#installation)

## Install on a clean setup

1. Back up your files off-device. A clean install with **Format Data** erases apps and internal storage.
2. Verify both downloads against their SHA-256 checksums. Follow the [device installation guide](INSTALL.md) to prepare TWRP and flash the correct ROM for your model. For an encrypted clean install, use external storage for the ZIPs rather than creating `/data/local/tmp` before the first boot.
3. After flashing the ROM, **stay in TWRP**. Select **Install**, choose the MindTheGapps ZIP, and confirm. If either ZIP reports an installation error, stop and review the recovery log before rebooting.
4. Once both packages have installed successfully, choose **Reboot → System**. To install without GApps, skip step 3.

If you already booted LineageOS without GApps, back up and start over with a clean install rather than adding GApps to the running setup. For updates on an existing GApps installation, check the ROM release notes: some builds do not restore add-ons automatically. To remove GApps, plan a clean reinstall without them; **Format Data alone does not remove recovery-installed GApps from system partitions**.
