# EXTENDROM_FDROID_REPOS

### State

|State|Branch|Supported Android versions|Tested on [1]|
|--|--|--|--|
|`STABLE`|`main`|`A9, A10, A11, A12, A13, A15`|`A9, A10, A11, A12, A13, A15`|

_[1] will very likely work on lower and/or higher Android versions, too_


### Flags

|flag|values|meaning|where to configure|
|--|--|--|--|
|`EXTENDROM_PACKAGES`|`additional_repos.xml`|trigger which just _enables_ `EXTENDROM_FDROID_REPOS`|`device/<vendor>/<model>/vendorsetup.sh`|
|`EXTENDROM_FDROID_REPOS`|can be set to any valid repo file name|will add specified F-Droid repositories|`device/<vendor>/<model>/vendorsetup.sh`|


#### Required flags

* `export EXTENDROM_PACKAGES = additional_repos.xml` _(**HAVE TO** be set! Only if set extendrom will add+merge `EXTENDROM_FDROID_REPOS`)_
* `export EXTENDROM_FDROID_REPOS = <file name>`
    * _Example: `export EXTENDROM_FDROID_REPOS="microg.xml briar.xml axpos.xml"`_

Valid values for `EXTENDROM_FDROID_REPOS` are the _file names_ as specified [here](https://github.com/sfX-android/android_vendor_extendrom/tree/main/fdroid_repos). 

> [!Note]
> _Even though you have to define `additional_repos.xml` in `EXTENDROM_PACKAGES` that xml is not pre-defined (i.e. empty). All parts are modular defined and merged during the build run with defined config files defined in `EXTENDROM_FDROID_REPOS`._

#### Optional flags

* N/A

