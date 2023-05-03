# WARNING

This is current **WIP** and so the following might not work or is not current and ofc all without any guarantees ;)

The idea was to provide a more straight forward way of pre-rooting without tampering around with stuff like a custom bootimage makefile.

This might or might not replace `EXTENDROM_PREROOT_BOOT` in its whole while there is no decision taken yet "how".

This branch also contains some important fixes which might causes issues in the past where pre-rooting wasn't working properly.

## EXTENDROM_PREROOT_BOOT

**Current state:** `testing` (branch `testing_magisk-ng`)

|flag|values|meaning|where to configure|
|--|--|--|--|
|EXTENDROM_PREROOT_BOOT|can be unset or `true`|must be `true` to activate patching a boot.img with MAGISK|`vendorsetup.sh`|

_**Pre-rooting with MAGISK seemingless within the AOSP build process while keeping AVB / DM-VERITY intact !**_

Important: This has been tested on the A/B device OnePlus 7T pro (hotdog) only!

#### Technical background (how does it work)
 
1. when executing `vendor/extendrom/er.sh` the [specified](https://github.com/sfX-android/android_vendor_extendrom/blob/main/repo/packages.txt) Magisk version will be downloaded, extracted and all necessary components moved to a temporary patch dir (out/.magisk)
1. When building your ROM a **completely unmodified** [magisk boot_patch.sh](https://github.com/topjohnwu/Magisk/blob/master/scripts/boot_patch.sh) will be executed (also a **completely unmodified** [utils_functions.sh](https://github.com/topjohnwu/Magisk/blob/master/scripts/util_functions.sh) gets included) which actually does the patching of your boot.img like the Magisk App would do.

#### Choose the right extendrom branch

You might noticed that extendrom has several branches:

- `testing_magisk-ng` -> usually the greatest and latest
- `magisk_vXX` -> always kept up2date with `main` with the only diff of the given specific Magisk (Major) release

so choose e.g. `magisk_v24` to get the latest v24 magisk release or `magisk_v20` for the latest v20 etc.

#### Required flags (`device/<vendor>/<model>/vendorsetup.sh`)

* `EXTENDROM_PREROOT_BOOT = true`
* `EXTENDROM_PACKAGES = Magisk | SignMagisk`
* `MAGISK_TARGET_ARCH=arm` -> OPTIONAL: when using 32-bit devices (ONLY then)*

_(*)note: `MAGISK_TARGET_ARCH` will be parsed when set in your `vendorsetup.sh` or specified as env variable._
_It can be `arm` or `arm64` which will copy the correct libs according to whats specified._
_If unset the default is expecting `arm64` - so ensure you set it for 32-bit devices (see above)!_

Note: There is no custom mkbootimg.mk required anymore! This is included in extendrom from now on.

This comes with a disadvantage: if you need a custom bootimg makefile `BOARD_CUSTOM_BOOTIMG_MK := xxxxxxx` in your `BoardConfig.mk` then you need to adjust it manually. There is no generic way to solve this but check out the extendrom make file [here](https://github.com/sfX-android/android_vendor_extendrom/blob/testing_magisk-ng/preroot_bootimg.mk) and the old guide explaining everything needed [here](EXTENDROM_PREROOT_BOOT)
