# Moto Camera 4 (v9.1.22.52) for Moto G200 5G (`xpeng`)

Prebuilt Motorola Camera 4 (adapted from Edge 50 Ultra) + AI content provider + Motorola framework dependencies for Android 17 / Linux 6.6 AOSP ROMs on `xpeng`.

## Usage

Clone with Git LFS into `vendor/motorola/MotCamera4`:

```bash
git clone -b lineage-24.0-6.6 https://github.com/EzerXDA/android_vendor_motorola_MotCamera4-xpeng.git vendor/motorola/MotCamera4
```

Then inherit in your device tree (`device.mk`):

```makefile
$(call inherit-product-if-exists, vendor/motorola/MotCamera4/motcamera4.mk)
```
