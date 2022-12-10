# repo/packages.txt 

[source](/sfX-android/android_vendor_extendrom/blob/main/repo/packages.txt)

## FORMAT 

(this is 1-line but splitted here for better readability)

~~~
   <filename-for-download-uri>|
   <download-uri-without-filename>|
   <install-path>|
   <target-filename>;<PRESIGNED or path to certs>|
   <true|false> to verify GPG signature or not|   --> [1]
   LOCAL_OVERRIDES_PACKAGES delimited by ";"|
   LOCAL_REQUIRED_MODULES delimited by ";"
~~~
[1] _note: verifying GPG signatures requires that a filename with .asc extension is on the specified repo available_

set the above in 1 line like this:

~~~
<filename-for-download-uri>|<download-uri-without-filename>|<install-path>|<target-filename>;<PRESIGNED or path to certs>|<true|false>|LOCAL_OVERRIDES_PACKAGES|LOCAL_REQUIRED_MODULES
~~~

### special keywords

- `FDROIDREPO` (download-uri): will use the f-droid repo (or mirror) specified in `get_prebuilts.sh`
- `LATEST` (filename. replacing a version number of an APK): instead of a specific version fetch the latest version (works for FDROID only)
      e.g. `org.fdroid.fdroid_1012003.apk` becomes `org.fdroid.fdroid_LATEST.apk`
- `PRESIGNED` or `<path to certs>` or any other allowed value for [LOCAL_CERTIFICATE](https://source.android.com/docs/core/ota/sign_builds#certificates-keys):
    - When using `PRESIGNED` it will be assumed the apk is already signed. 
    - When specifying `<path to certs>` that path must be available in your android sources root directory and the key must be set without an extension (e.g. `user-keys/shared` for the full filename and path `<android-sources-dir>/user-keys/shared.x509.pem`)
    - When specifying one of the special keywords ( `testkey`, `platform` _(attention as this gives system wide access)_, `shared`,  `media`,  `networkstack`) ensure you are using the one matching [your needs](https://source.android.com/docs/core/ota/sign_builds#certificates-keys)

## Examples

~~~
    itsme_LATEST.apk|FDROIDREPO|app|itsme.apk;user-keys/shared|true|Launcher;Home|libfoo;libmaa|
    itsme.apk|http://dlurl.local|app|itsme.apk;PRESIGNED|false|Launcher912;Home|libfoo;libmaa|
    itsme.apk|http://dlurl.local|app|itsme.apk;testkey|false|Launcher912;Home|libfoo;libmaa|
~~~