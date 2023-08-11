# EXTENDROM_SIGNING_PATCHES

### State

|State|Branch|Supported Android versions|Tested on [1]|
|--|--|--|--|
|`STABLE`|`main`|`A9, A10, A11, A12, A13`| `A10, A12, A13`|

_[1] will very likely work on lower and/or higher Android versions, too_


### Flags

|flag|values|meaning|where to configure|
|--|--|--|--|
|EXTENDROM_SIGNING_PATCHES|can be unset or `true`|must be `true` to activate patching android sources|`vendorsetup.sh`|


#### Required flags (`device/<vendor>/<model>/vendorsetup.sh`)

* `EXTENDROM_SIGNING_PATCHES = true`

This adds support for 

- increased key size within the system update engine, allowing to verify OTA packages signed up to **sha256 + 8192bit**

#### Optional flags (`device/<vendor>/<model>/vendorsetup.sh`)

* N/A