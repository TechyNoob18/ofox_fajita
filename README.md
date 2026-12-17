# OrangeFox Recovery Device Tree — OnePlus 6T (`fajita`) [Kernel 4.19 | Android 17]

This repository is forked from and builds upon [Wishmasterflo/ofox_fajita](https://github.com/Wishmasterflo/ofox_fajita).

> **WARNING:** This build is **strictly for Linux 4.19 kernels only (primarily targeting Android 17 ROMs)** — it is **NOT** compatible with Linux 4.9 setups due to `dtbo` mismatch.

- **Maintainer:** `TechyNoob`
- **Base:** OrangeFox `fox_12.1` (`R12.1` unofficial)
- **Device:** OnePlus 6T (`fajita`)

---

## Key Fixes Included
- **Android 17 FBE Decryption:** `Decrypt.cpp` DE key reload on remount, `keystore2` DB sync (`sync_keystore2_db()`), `FsCrypt.cpp` v2 option handling, and `KeyUtil.cpp` v2 key installation.
- **LZMA Ramdisk Compression:** `lzma -9` ramdisk compression (`BOARD_RAMDISK_USE_LZMA=true`) to keep the total boot image under the 40 MB bootloader limit (`~39 MB`).
- **ADB & MTP Support:** Explicit `a600000.dwc3` UDC, `configfs` ADB + `ffs.mtp` setup in `init.recovery.qcom.rc` and `init.recovery.usb.rc`.
- **Orange Splash & UI:** `TARGET_RECOVERY_PIXEL_FORMAT := RGBX_8888` (`DRM_FORMAT_XBGR8888`) to fix R/B channel swap, plus `OF_SCREEN_H=2340` layout and silenced benign render error logs.
- **Installer Zip Improvements:** Preserves existing Magisk / APatch / KernelSU root, supports `OnePlus6T` device assert, and includes Magisk v31.1 in Fox Addon.

---

## Applying Source Patches
Before building, apply the patches from [`patches/`](patches/) to the corresponding repositories in your OrangeFox `fox_12.1` source tree:

```bash
git -C system/vold apply ../../device/oneplus/fajita/patches/system_vold.patch
git -C bootable/recovery apply ../../device/oneplus/fajita/patches/bootable_recovery.patch
git -C build/soong apply ../../device/oneplus/fajita/patches/build_soong.patch
git -C vendor/recovery apply ../../device/oneplus/fajita/patches/vendor_recovery.patch
```

---

## Building
```bash
source build/envsetup.sh
lunch ofox_fajita-eng

export GOGC=25
export GOMEMLIMIT=2GiB
export _JAVA_OPTIONS="-Xmx2g"
export TARGET_PRODUCT=ofox_fajita
export TARGET_BUILD_VARIANT=eng
export TARGET_BUILD_TYPE=release
export BOARD_RAMDISK_USE_LZMA=true

build/soong/soong_ui.bash --make-mode bootimage -j1
```

---

## Testing via Fastboot
```bash
adb reboot bootloader
fastboot boot out/target/product/fajita/OrangeFox-R12.1-A17-Unofficial-fajita.img
```

---

## Credits
- **Wishmasterflo** (original `ofox_fajita` device tree)
- **OrangeFox Recovery Team**
- **TWRP**
- **LineageOS**
- **TechyNoob**
