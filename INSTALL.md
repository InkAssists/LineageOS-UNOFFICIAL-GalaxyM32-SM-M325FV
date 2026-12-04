# Installation — Galaxy M32 4G (SM-M325FV)

Back up your data off-device before unlocking or formatting. Verify the ROM ZIP against the SHA-256 file attached to the release.


Use the `m32` build for SM-M325FV only — do not cross-flash with the SM-M325F build.

### 1. Unlock the bootloader

1. Settings → About phone → tap **Build number** seven times
2. Developer options → enable **OEM unlocking** and **USB debugging**
3. Power the phone **fully off**
4. Hold **Volume Down + Volume Up** and plug in the USB cable — the unlock warning appears
5. Confirm with **Volume Up** (this wipes the device)
6. After boot check: `adb shell getprop ro.boot.vbmeta.device_state` → `unlocked`

### 2. Flash TWRP + vbmeta disabler (download mode)

Both go in the same step: TWRP itself is unsigned, so stock AVB verification has to be
switched off or the recovery will not boot.

1. Power off, then hold **Power + Volume Down** → download mode
2. Windows: Odin — `recovery.img.tar` **in AP**, `vbmeta.img.tar` (the vbmeta disabler)
   **in USERDATA**, **uncheck Auto-Reboot**, start
   Linux: `systemctl stop ModemManager`, then
   `heimdall flash --recovery recovery.img --vbmeta vbmeta.img --no-reboot`
   (partition names are lowercase: `recovery`, `vbmeta`)
3. Wait for the flash, the phone stays in download mode

This is a first-install step. Check the release notes for the ZIP you are installing;
the current EU release does not rewrite DTBO or vbmeta.

### 3. Boot into TWRP

- Hold **Power + Volume Up** until the Samsung logo shows, then release
- If it boots the system instead: hold **Volume Down + Power** until the screen goes
  black, then immediately switch to **Volume Up + Power**

TWRP 3.6.11 starts. Don't let it time out into the system.

### 4. First install only: flash multidisabler

Only needed **once**, when the phone still runs Samsung stock firmware — it removes Samsung's
verity/force-encrypt flags so TWRP can format `/data` and the ROM is not blocked on boot.

- TWRP → **Install** → pick `multidisabler.zip` → swipe to confirm
- Do not rerun it for routine LineageOS updates. Current ROM builds use file-based and
  userdata metadata encryption.

### 5. Clean flash

1. **Wipe → Format Data** → type `yes` (erases internal storage; required because stock
   `/data` is f2fs with metadata encryption)
2. Use a microSD card readable in TWRP for the verified ROM ZIP. Do not stage it in
   `/data/local/tmp` after formatting: creating that directory from recovery can prevent
   an encrypted clean install from booting.
3. TWRP → **Install** → **Select Storage** → select the microSD card and the ROM ZIP.
4. If you want Google Apps, follow the [optional GApps guide](GAPPS.md) **before the first system boot**. Otherwise choose **Reboot → System** after a successful install.
5. First boot takes ~5 minutes. adb is off again until you re-enable Developer options
   and USB debugging

TWRP stays on the recovery partition — this build no longer ships the Lineage recovery
updater.

**Never relock the bootloader** (hardbrick).

After boot, compare `adb shell getprop ro.build.version.incremental` with the build ID in the [release notes](https://github.com/InkAssists/LineageOS-UNOFFICIAL-GalaxyM32-SM-M325FV/releases).
