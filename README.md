# OrangeFox Recovery Device Tree — OnePlus 6T (`fajita`) [Kernel 4.19 | Android 17]

This repository is forked from and builds upon [Wishmasterflo/ofox_fajita](https://github.com/Wishmasterflo/ofox_fajita).

> **WARNING:** This build is **strictly for Linux 4.19 kernels only (primarily targeting Android 17 ROMs)** — it is **NOT** compatible with Linux 4.9 setups due to `dtbo` mismatch.

- **Maintainer:** `TechyNoob`
- **Base:** OrangeFox `fox_12.1` (`R12.1` unofficial)
- **Device:** OnePlus 6T (`fajita`)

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
- **Wishmasterflo**
- **OrangeFox Recovery Team**
