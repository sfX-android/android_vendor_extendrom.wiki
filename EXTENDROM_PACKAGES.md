All options for the `EXTENDROM_PACKAGES` flag usually placed in `device/<vendor>/<model>/vendorsetup.sh`

|EXTENDROM_PACKAGES|description|
|--|--|
|`noEOSappstore`|removes the /e/ OS app store. background [here - FAQ 0](https://forum.xda-developers.com/showpost.php?p=83196387&postcount=2)|
|`F-Droid`|[what is that](https://f-droid.org/)|
|`F-DroidPrivilegedExtension`|read the [notes](https://github.com/sfX-android/android_vendor_extendrom#f-droid-notes) before enabling this!|
|`additional_repos.xml`|a lot of [pre-configured F-Droid repos](https://github.com/sfX-android/android_vendor_extendrom/blob/main/extra/additional_repos.xml) - MUST be enabled in F-Droid app first so you get what you want only|
|`AuroraStore`|an [alternative google play store client](http://auroraoss.com/) - get (almost) any google play app you want|
|`Phonesky`|the original Google Play store - but [patched](https://gitlab.com/Nanolx/microg-phonesky-iap-support) to allow in-app purchases on microG ROMs (e.g. /e/ OS)|
|`MicrogGmsCore`||
|`MagiskManager`||
|`DNS66`||
|`AdAway`||
|`Omega`||
|`Lawnchair-stable`||
|`Lawnchair-latest`||
|`K9-Mail-latest`||
|`Fennec`||
|`QKSMS`||
|`Etar`||

a current list of all available options can be found always [here](https://github.com/sfX-android/android_vendor_extendrom/blob/main/repo/packages.txt)
