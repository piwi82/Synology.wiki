# Package catalog

## Querying Synology's packages repository

* Method : `GET`
* Protocol : `https`
* Host : `payment.synology.com`
* Uri : `/api/getPackageList.php`
* Variables :
 * `unique` : the syntax is `synology_{arch}_{model}`, can be found using `> grep 'unique' /etc/synoinfo.conf`.
 * `arch` : the device architecture has the same value than the one displayed in `unique`.
 * `major` : the major version of DSM : **5**.2.5644
 * `minor` : the minor version of DSM : 5.**2**.5644
 * `build` : the build number of DSM : 5.2.**5644**
 * `language` : the interface language
 * `timezone` : the timezone
 * `package_update_channel` : used for beta packages visibility, the value can be `stable` or `beta`.

URL syntax :
<pre>https://payment.synology.com/api/getPackageList.php?unique={unique}&arch={arch}&major={major}&minor={minor}&build={build}&language={language}&timezone={timezone}&package_update_channel={package_update_channel}</pre>
Example :
<pre>https://payment.synology.com/api/getPackageList.php?unique=synology_monaco_216play&arch=monaco&major=5&minor=2&build=5644&language=enu&timezone=Amsterdam&package_update_channel=stable</pre>