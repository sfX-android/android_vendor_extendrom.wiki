# EXTENDROM_ALLOW_ANY_CALL_RECORDING

## :warning: WARNING :warning:
Enabling / Disabling this option happens on your own responsibility as this might not be legal in your country. See [here](https://github.com/LineageOS/android_packages_apps_Dialer/blob/lineage-21.0/java/com/android/dialer/callrecord/res/xml/call_record_states.xml) for a list which might be incomplete though.


### State

|State|Branch|Supported Android versions|Tested on [1]|
|--|--|--|--|
|`STABLE`|`main`|`A9, A10, A11, A12, A13`| `A11`|

_[1] will very likely work on lower and/or higher Android versions, too_


### Flags

|flag|values|meaning|where to configure|
|--|--|--|--|
|EXTENDROM_ALLOW_ANY_CALL_RECORDING|can be unset or `true`|must be `true` to activate call recording in developer options|`device/<vendor>/<model>/vendorsetup.sh`|


#### Required flags (`device/<vendor>/<model>/vendorsetup.sh`)

* `export EXTENDROM_ALLOW_ANY_CALL_RECORDING=true`

This adds support for:

- Call recording - regardless of the country

1. it will add a new option in "Developer Options" named `Disable call recording restrictions`
1. when enabled any country check will be bypassed and the recording button is shown during a call
1. call recordings are saved at their default location (i.e. `Music / Call Recordings`)as an AMR file which can be played with e.g. VLC player

Enabling/Disabling does **not** require a reboot.

#### Optional flags (`device/<vendor>/<model>/vendorsetup.sh`)

* N/A