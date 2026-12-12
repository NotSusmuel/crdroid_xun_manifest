# crDroid 17.0 (Android 17) Manifest & Patches for Xiaomi Redmi Pad SE (`xun`)

## Verified Working on Hardware
- Boot & UI (crDroid 17.0 / `CR_VERSION=13.2`, vanilla / no GApps)
- Touchscreen (Huaxing FT8203 in both Android and OrangeFox 12.1)
- Wi-Fi (5 GHz 11ac), browser loading, APK installs
- Bluetooth audio & AVRCP absolute volume
- Speaker & Microphone (source-built AudioReach HAL)
- Front & Rear Cameras (Aperture)
- Auto-brightness (virtual light sensor)
- Battery & charging reporting
- KernelSU v3.3.1 LKM (`init_boot.img` patch)

## Published Repositories
- `NotSusmuel/android_device_xiaomi_xun` (`crdroid-17.0`)
- `NotSusmuel/android_vendor_xiaomi_xun` (`crdroid-17.0`)
- `NotSusmuel/android_device_qcom_sepolicy_vndr_sm6225` (`crdroid-17.0`)
- `NotSusmuel/android_hardware_qcom-caf_common` (`crdroid-17.0`)
- `NotSusmuel/android_hardware_qcom-caf_sm6225_display` (`crdroid-17.0`)
- `NotSusmuel/android_hardware_qcom_audio-ar` (`crdroid-17.0`)
- `NotSusmuel/android_hardware_xiaomi` (`crdroid-17.0`)
- `NotSusmuel/custom_recovery_tree_xiaomi_xun` (`ofox-12.1`, Huaxing FT8203 touch firmware)

## Build Instructions
```bash
repo init -u https://github.com/crdroidandroid/android.git -b 17.0 --git-lfs
mkdir -p .repo/local_manifests
cp xun.xml .repo/local_manifests/xun.xml
repo sync -c --no-tags --no-clone-bundle

# Apply required framework/HAL patches
git -C hardware/interfaces apply /path/to/patches/hardware_interfaces_wifi_chip.patch
# Optional: disable crDroid donation notification
git -C packages/apps/crDroidSettings apply /path/to/patches/crdroid_disable_donate_ads.patch

source build/envsetup.sh
breakfast xun
mka bacon check-vintf-all
```

## OrangeFox 12.1
- Recovery tree: `NotSusmuel/custom_recovery_tree_xiaomi_xun` (branch `ofox-12.1`)
- Optional patch for `bootable/recovery`: `patches/orangefox_disable_mtp_dark_mode.patch` (forces MTP off on boot for reliable ADB and enables dark theme by default)

## Credits
- Upstream `xun` trees: `Xiaomi-Redmi-Pad-SE-Resources`
- SM6225 HALs & sepolicy base: `uzbforce` and `LineageOS`
- OrangeFox tree base: `CrisCW1990`
- crDroid Android team

---
<sub>Ported and debugged with AI assistance.</sub>
