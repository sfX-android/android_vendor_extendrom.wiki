
|flag|values|meaning|where to configure|
|--|--|--|--|
|ENABLE_EXTENDROM|can be unset, `true` or `false`|must be `true` to activate using vendor/extendrom|`vendorsetup.sh` or `<device>.mk`|
|EOS_GESTURES(*)|can be unset, `true` or `false`|must be `true`to enable gesture support for /e/ OS|`vendorsetup.sh`|
|EXTENDROM_PACKAGES|list of packages to install/handle|here you control what should be integrated in your ROM and what not. All details [here](EXTENDROM_PACKAGES)|`vendorsetup.sh`|

note:<br/>
all flags HAVE TO be exported (i.e. `export <FLAG>=<value>`)


### (*)EOS_GESTURES

1. The current implementation is "just" a workaround and not a fix. When enabled _TrebuchetQuickStep_ will be included as an activity recents provider as the /e/ launcher (BLISS) does not provide it. That means: when you enable this you **will get Trebuchet as a Launcher in any case ON TOP of BLISS** (i.e. you will have 2 Launchers in your ROM and get asked on very first start which to choose) - there is no way around it (yet). I mean sure.. there is a way: you can use another Launcher as your default launcher and use an overlay to set it hard-coded to that one but thats out of scope here and is too less flexible.
1. The recents provider is implemented by an overlay which respects your home launcher. While BLISS will just work as well you could also install any other Launcher and it will work there as well.
1. in order to use that flag you actually need to add this to your manifest:
~~~
<project path="packages/apps/Trebuchet" name="LineageOS/android_packages_apps_Trebuchet" remote="github" revision="lineage-<version>" />
~~~