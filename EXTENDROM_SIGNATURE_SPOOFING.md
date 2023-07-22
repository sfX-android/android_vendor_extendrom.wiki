# EXTENDROM_SIGNATURE_SPOOFING

### State

|State|Branch|Supported Android version(s)|Tested on|Description|
|--|--|--|--|--|
|`BETA`|`sp5`|`A13`|`A13`|see [here](Signature-spoofing-support)|

In theory this can all be backported to any other version as well - likely A10 support will come soon.

### Flags

|flag|values|meaning|where to configure|
|--|--|--|--|
|EXTENDROM_SIGNATURE_SPOOFING|can be unset or `true`|must be `true` to activate patching your sources to add signature spoofing support|`vendorsetup.sh`|
|EXTENDROM_SIGSPOOF_RESET|Optional: can be unset, `true` or `false`| extendrom will by default do a hard reset of each path it will patch. You can prevent this when setting this to `false` but patching might fail then|`vendorsetup.sh`|
|EXTENDROM_SIGSPOOF_FORCE_PDIR|Optional: can be unset or the full path containing the spoofing patches (see technical details)|extendrom will detect your `TARGET_PRODUCT` (i.e. usually what you specify when doing a breakfast or lunch command) and android version you build for. Depending on that the patch path will be auto detected (e.g. building a LineageOS 20 (based) ROM results in `vendor/extendrom.../lineage/A13` or `axp/A13` etc)|`vendorsetup.sh`|

#### Technical background (how does it work)

TBD

#### Required flags (`device/<vendor>/<model>/vendorsetup.sh`)

* `EXTENDROM_SIGNATURE_SPOOFING = true`

#### Optional flags (`device/<vendor>/<model>/vendorsetup.sh`)

* `EXTENDROM_SIGSPOOF_RESET`
* `EXTENDROM_SIGSPOOF_FORCE_PDIR` 
