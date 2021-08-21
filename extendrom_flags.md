
|flag|values|meaning|where to configure|
|--|--|--|--|
|ENABLE_EXTENDROM|can be unset, `true` or `false`|must be `true` to activate using vendor/extendrom|`vendorsetup.sh` or `<device>.mk`|
|EOS_GESTURES(*)|can be unset, `true` or `false`|must be `true`to enable gesture support for /e/ OS|`vendorsetup.sh`|
|EXTENDROM_PACKAGES|list of packages to install/handle|here you control what should be integrated in your ROM and what not. All details [here](EXTENDROM_PACKAGES)|`vendorsetup.sh`|
|EXTENDROM_SIGN_ALL_APKS (**)|can be unset, `true` or `false`|must be `true` to sign all EXTENDROM APK's with your own key|`vendorsetup.sh`|

note:<br/>
all flags HAVE TO be exported (i.e. `export <FLAG>=<value>`)


### (*)EOS_GESTURES

1. The current implementation is "just" a workaround and not a fix. When enabled _TrebuchetQuickStep_ will be included as an activity recents provider as the /e/ launcher (BLISS) does not provide it. That means: when you enable this you **will get Trebuchet as a Launcher in any case ON TOP of BLISS** (i.e. you will have 2 Launchers in your ROM and get asked on very first start which to choose) - there is no way around it (yet). I mean sure.. there is a way: you can use another Launcher as your default launcher and use an overlay to set it hard-coded to that one but thats out of scope here and is too less flexible.
1. The recents provider is implemented by an overlay which respects your home launcher. While BLISS will just work as well you could also install any other Launcher and it will work there as well.
1. in order to use that flag you actually need to add this to your manifest:
~~~
<project path="packages/apps/Trebuchet" name="LineageOS/android_packages_apps_Trebuchet" remote="github" revision="lineage-<version>" />
~~~

### (**)EXTENDROM_SIGN_ALL_APKS

The only reason why you want to set this to `true` is VERY rare and only useful when building a ROM made for a locked bootloader. Yes this is possible for several devices like almost all Google phones but also for Oneplus and some others (but they are rare).

When using a locked bootloader you could sign all your APK's with your own key which is what this flag ensures.

This comes with a (big) disadvantage: Keep in mind that APK's which are included in your ROM for locked devices means they cannot be updated other then with your ROM. If you include F-Droid and want to update it it will be rejected as the signing keys are different.

So actually who wants to use that flag?? 

(**both** must apply)
* when your device running your custom ROM has a locked bootloader
* you are ultra paranoid and do not want to allow any updates of pre-packaged APK's

**TL;DR:** <br/>
99 of 100 won't enable this flag ;)