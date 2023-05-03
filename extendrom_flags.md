# Available flags

all flags HAVE TO be exported (i.e. `export <FLAG>=<value>`) when using `vendorsetup.sh`

* [ENABLE_EXTENDROM](#ENABLE_EXTENDROM)
* [EXTENDROM_PACKAGES](#EXTENDROM_PACKAGES)
* [EXTENDROM_PREROOT_BOOT](#EXTENDROM_PREROOT_BOOT)
* [EXTENDROM_BOOT_DEBUG](#EXTENDROM_BOOT_DEBUG)
  * [EXTENDROM_DEBUG_PATH](#EXTENDROM_BOOT_DEBUG)

----

* [EOS_GESTURES (DEPRECATED)](extendrom_flags#eos_gestures-deprecated)
* [EXTENDROM_SIGN_ALL_APKS (DEPRECATED)](extendrom_flags#EXTENDROM_SIGN_ALL_APKS-deprecated)

## ENABLE_EXTENDROM

**Current state:** `stable`

|flag|values|meaning|where to configure|
|--|--|--|--|
|ENABLE_EXTENDROM|can be unset, `true` or `false`|must be `true` to activate using vendor/extendrom|`vendorsetup.sh` or `<device>.mk`|

This actually enables extendrom. Even when included in your device.mk this flag must be set to `true` to actually activate extendrom. This ensures that you can easily switch and control wether you want to use extendrom or not - while keeping all other config flags intact.

## EXTENDROM_PACKAGES

**Current state:** `stable`

|flag|values|meaning|where to configure|
|--|--|--|--|
|EXTENDROM_PACKAGES|list of packages to install/handle|here you control what should be integrated in your ROM and what not. All details [here](EXTENDROM_PACKAGES)|`vendorsetup.sh`|

One of the most used flags (imho), here you set which app packages you want to add or remove.


## EXTENDROM_PREROOT_BOOT

**Current state:** `stable` (branch `main` and any `magisk_xx`) <br/>
**Current state:** `testing` (branch `testing_magisk-ng`) -> see [here](EXTENDROM_PREROOT_BOOT-NG)

|flag|values|meaning|where to configure|
|--|--|--|--|
|EXTENDROM_PREROOT_BOOT|can be unset or `true`|must be `true` to activate patching a boot.img with MAGISK|`vendorsetup.sh`|

_**Pre-rooting with MAGISK seemingless within the AOSP build process while keeping AVB / DM-VERITY intact !**_

Important: This has been tested on the A/B device OnePlus 7T pro (hotdog) only! No idea what happens on devices without a dedicated recovery partition / boot image without ramdisk. I guess it just means adding INSTALLED_RECOVERYIMAGE_TARGET to mkbootimg.mk as it all uses the internal magisk functions for patching.

#### Technical background (how does it work)
 
1. when executing `vendor/extendrom/get_prebuilts.sh` the [specified](https://github.com/sfX-android/android_vendor_extendrom/blob/main/repo/packages.txt) Magisk version will be downloaded, extracted and all necessary components moved to a temporary patch dir (out/.magisk)
1. When building your ROM a completely unmodified [magisk boot_patch.sh](https://github.com/topjohnwu/Magisk/blob/master/scripts/boot_patch.sh) will be executed (also a completely unmodified [utils_functions.sh](https://github.com/topjohnwu/Magisk/blob/master/scripts/util_functions.sh) gets included) which actually does the patching of your boot.img like the Magisk App would do.

#### Choose the right extendrom branch

You might noticed that extendrom has several branches:

- `main` -> usually the greatest and latest but sometimes Magisk had caused issues in the past on new releases
- `magisk_vXX` -> always kept up2date with `main` with the only diff of the given specific Magisk (Major) release

so choose e.g. `magisk_v24` to get the latest v24 magisk release or `magisk_v20` for the latest v20 etc.

#### Required flags (`device/<vendor>/<model>/vendorsetup.sh`)

* `EXTENDROM_PREROOT_BOOT = true`
* `EXTENDROM_PACKAGES = Magisk | SignMagisk`
* `MAGISK_TARGET_ARCH=arm` -> OPTIONAL: when using 32bit devices (ONLY then)*

_(*)note: `MAGISK_TARGET_ARCH` will be parsed when set in your `vendorsetup.sh` or specified as env variable._
_It can be `arm` or `arm64` which will copy the correct libs according to whats specified._
_If unset the default is expecting `arm64` - so ensure you set it for 32bit devices (see above)!_

#### Required mkbootimg.mk

When you enable this flag you HAVE to use a **custom mkbootimg.mk** in order to make use of it. That means you have to set this in your `BoardConfig.mk`:

`BOARD_CUSTOM_BOOTIMG_MK := $(DEVICE_PATH)/mkbootimg.mk`

A fully working example configuration for a mkbootimg.mk can be [found here](https://github.com/sfX-android/android_device_oneplus_hotdog/blob/eos-q_lockedbl/mkbootimg.mk). Note: that can differ from what you need, especially Samsung devices are different / having often one which need to be adapted accordingly.

not all devices can / will use the same `mkbootimg.mk`. You need to check `build/core/Makefile` -> `$(INSTALLED_BOOTIMAGE_TARGET):` to identify if you need to adapt this or not. Here are the most important things you need to do:

1. add: `ROOTBOOT := $(shell echo $$EXTENDROM_PREROOT_BOOT)` at the top / first line
1. add: `ROOT_BOOT_BIN := $(OUT_DIR)/.magisk/boot_patch.sh` at the top / second line
1. copy the whole (matching to your device..) `$(INSTALLED_BOOTIMAGE_TARGET):` block from `build/core/Makefile`
1. add: `@/bin/bash $(ROOT_BOOT_BIN) $$PWD/$@` in the block of `$(INSTALLED_BOOTIMAGE_TARGET):` , AFTER the `MKBOOTIMG` line and BEFORE any AVB line
1. add: `@cp -v $(OUT_DIR)/.magisk/new-boot.img  $(PRODUCT_OUT)/boot.img` after that

some notes:

* `ROOT_BOOT_BIN` is the script coming with vendor/extendrom which does the pre-rooting and `$$PWD` is needed as it expects an absolute path
* Notice: When using AVB / dm-verity this path `--image $(OUT_DIR)/.magisk/IMAGES/boot.img` is important exactly like that as well
* Even though you might not want to use the recovery coming with the ROM you are building -> when specifying a custom mkbootimg.mk you also might have to set `INSTALLED_RECOVERYIMAGE_TARGET `here as well!
* When it comes to AVB / dm-verity it is important to set the pre-root script BEFORE adding the hash footer (obviously). The result is a boot image accepted by a locked bootloader **(when your bootloader supports custom ROMs / keys**) which means you can use a custom ROM + MAGISK and all that on a fully locked device.. 
* The given mkbookimg.mk example also contains a block for using a prebuilt recovery which is not in scope of this documentation so you likely need to change that block completely (check your `build/core/Makefile` again)
* last but not least the example file handles rooting or not rooting automatically depending if the flag `EXTENDROM_PREROOT_BOOT = true` has been set or not. If you always wanna root you can leave out that part ofc (but the flag needs to be set always).

## EXTENDROM_BOOT_DEBUG

**Current state:** `testing` (only available in `testing` branch)

|flag|values|meaning|where to configure|
|--|--|--|--|
|EXTENDROM_BOOT_DEBUG|can be unset or `true`|set to `true` if you want to activate the boot debugger|`vendorsetup.sh` or `<device>.mk`|
|EXTENDROM_DEBUG_PATH|set this only when you need to override the default*|the full path where logs get saved to|`vendorsetup.sh` or `<device>.mk`|

_*Default path for `EXTENDROM_DEBUG_PATH`:_ **/data/vendor_de/debug/**

Enables a logcat debugger running as early as possible to catch boot errors, early sepolicy denials and any other issues which might occur during boot. Keep in mind that on non-`eng` builds you will be too late usually when you do `adb logcat` while booting. The logcat buffer get overwritten too quickly - especially on recurring crashes during boot etc.

Just set `export EXTENDROM_BOOT_DEBUG=true` and you are good to go. Actually nothing else is needed. This should support encrypted devices and `selinux=enforcing` out of the box without any changes. 

- **Note1:** `EXTENDROM_DEBUG_PATH` cannot be accessed by a regular user so you need either root or a recovery allowing to pull the logs - later.
- **Note2:** The default `EXTENDROM_DEBUG_PATH` will **NOT** get encrypted when using FBE* so you can access it via recovery.
- **Note3:** Besides [Changing EXTENDROM_DEBUG_PATH](#changing-extendrom_debug_path): If you cannot use the default path you can also set `export EXTENDROM_DEBUG_PATH=/cache/debug`. This path is also fully supported when `selinux=enforcing`. <br/>
The reasons why `/cache/debug` is **not** the default (anymore) are:
  - some devices have a very small cache partition which either causes unexpected crashes or simply don't get relevant logs
  - during e.g. the (force) encryption process the cache get even **cleared** so it is not very useful at all (while sometimes better then nothing ofc)

_*FBE = "File Based Encryption". FDE = "Full Disk Encryption". If your device uses the (now deprecated) FDE method the `EXTENDROM_DEBUG_PATH` should go to e.g. `/cache/debug` as due to the nature of FDE there is no exclusion of paths possible. Read **Note3** above though._

### Changing `EXTENDROM_DEBUG_PATH`

If you are **NOT** using encryption (_FBE*_) and you don't enforce selinux you can basically choose any path you wish for `EXTENDROM_DEBUG_PATH`.
When you are trying to debug (_FBE*_) encrypted devices though you might have to choose a proper path so you can access
it later when boot fails.

`EXTENDROM_BOOT_DEBUG` comes with all required sepolicies so supports `selinux=enforcing` builds. Speaking of that if you change `EXTENDROM_DEBUG_PATH` to anything other then the default (see above) you likely have to fight with selinux. So change this variable only if you run selinux in permissive mode or if you know how to write own selinux policies.

The following is just for those wanting to change `EXTENDROM_DEBUG_PATH` and having **FBE enabled**.

Depending on which Android version you build on there are several options to set `EXTENDROM_DEBUG_PATH` on _FBE encrypted_ devices:

**Android 9** and lower hard coded encryption exceptions here:
- https://cs.android.com/android/platform/superproject/+/android-9.0.0_r34:system/extras/ext4_utils/ext4_crypt_init_extensions.cpp;l=85-94
  - e.g. `/data/data`, `/data/user` etc. 
  - Recommended setting: _keep the default (see above)_

**Android 10** hard coded encryption exceptions here:
- https://cs.android.com/android/platform/superproject/+/android-10.0.0_r18:system/extras/libfscrypt/fscrypt_init_extensions.cpp;l=83-95
  - e.g. `/data/data`, `/data/user` etc
  - Recommended setting: _keep the default (see above)_

**Android 11** and later:
- here things become easy finally. The debug path can be handled directly within init and the `mkdir` [command](https://android.googlesource.com/platform/system/core/+/refs/heads/android11-release/init/README.md#commands) (`encryption=None`)
that means you can basically use any path which is writable at boot time.
- While you are free to choose any it is recommended setting `export EXTENDROM_DEBUG_PATH=/data/vendor_de/debug` even for A11 and later. This way you don't have to care about selinux.<br/>
- Note: For Android 11 and later extendrom will automatically ensure that whatever path you use as `EXTENDROM_DEBUG_PATH` it will **NOT** get encrypted - so you can access it via recovery.

----

# DEPRECATED

The following flags should not be used anymore and they might be removed at any time

#### EOS_GESTURES (DEPRECATED)

**Current state:** `deprecated`

|flag|values|meaning|where to configure|
|--|--|--|--|
|EOS_GESTURES|can be unset, `true` or `false`|must be `true`to enable gesture support for /e/ OS|`vendorsetup.sh`|

**note:** Gesture support finally made it into /e/ OS so this flag is usually not required anymore.


1. The current implementation is "just" a workaround and not a fix. When enabled _TrebuchetQuickStep_ will be included as an activity recents provider as the /e/ launcher (BLISS) does not provide it. That means: when you enable this you **will get Trebuchet as a Launcher in any case ON TOP of BLISS** (i.e. you will have 2 Launchers in your ROM and get asked on very first start which to choose) - there is no way around it (yet). I mean sure.. there is a way: you can use another Launcher as your default launcher and use an overlay to set it hard-coded to that one but thats out of scope here and is too less flexible.
1. The recents provider is implemented by an overlay which respects your home launcher. While BLISS will just work as well you could also install any other Launcher and it will work there as well.
1. in order to use that flag you actually need to add this to your manifest:
~~~
<project path="packages/apps/Trebuchet" name="LineageOS/android_packages_apps_Trebuchet" remote="github" revision="lineage-<version>" />
~~~

#### EXTENDROM_SIGN_ALL_APKS (DEPRECATED)

**Current state:** `deprecated`

|flag|values|meaning|where to configure|
|--|--|--|--|
|EXTENDROM_SIGN_ALL_APKS|can be unset, `true` or `false`|must be `true` to sign all EXTENDROM APK's with your own key|`vendorsetup.sh`|

* if you do not care about **security**: _no need for this flag_
* if you do not build for a **locked** bootloader: _no need for this flag_

actually **999 of 1000** will **not** need/want to set this.

The only reason why you want to set this to `true` is VERY rare and only useful when building a custom OS which you want to complete lock down to limit users. When using this flag a user cannot update any of the extendrom packages set without a new version of your OS. This can be seen as a security feature (or the opposite) as long as you provide regular OS upgrades including app updates (e.g. by OTA).

So this means: If you include F-Droid and want to update it it will be rejected as the signing keys are different.

So actually who wants to use that flag?

* when you are paranoid, your device running your custom OS has a locked bootloader and you want to prevent app updates of extendrom packages
* or you (just) do not want to allow any updates of pre-packaged APK's because ...?!

**Requirements**

when you enable this flag your own generated keys **must** be stored in the path `user-keys/` and the key `shared.x509.pem` from within that directory will be used for all APK signing. This might change in the future to be more flexible but atm it works like that.