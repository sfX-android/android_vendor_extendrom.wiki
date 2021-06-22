
|flag|values|meaning|where to configure|
|--|--|--|--|
|ENABLE_EXTENDROM|can be unset, `true` or `false`|must be `true` to activate using vendor/extendrom|`vendorsetup.sh` or `<device>.mk`|
|EOS_GESTURES|can be unset, `true` or `false`|must be `true`to enable gesture support for /e/ OS|`vendorsetup.sh`|
|EXTENDROM_PACKAGES|list of packages to install/handle|here you control what should be integrated in your ROM and what not. All details [here](EXTENDROM_PACKAGES)|`vendorsetup.sh`|

note:<br/>
all flags HAVE TO be exported (i.e. `export <FLAG>=<value>`)
