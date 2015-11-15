# Package catalog

## Querying Synology's catalog

* Method : `GET`
* Protocol : `https`
* Host : `payment.synology.com`
* Uri : `/api/getPackageList.php`
* Variables :
 * `unique` : the syntax is `synology_{arch}_{model}`, can be found using `> grep 'unique' /etc/synoinfo.conf`.
 * `arch` : the architecture has the same value than the one displayed in `unique`.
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

## The catalog ##

Global structure :
<pre>{
	"packages": [
		{
			# Package 1 variables #
		},{
			# Package 2 variables #
		},
		...
	],
	"recommended": [
		"Package 1 name",
		"Package 2 name",
		...
	]
}</pre>
`recommended`, `category` and `subcategory` seems to work only for official packages.

Truncated example :
<pre>{
	"packages": [
		{
			...
		},{
			"recent_download_count": 8146,
			"download_count": 114220,
			"category": 4,
			"subcategory": 0,
			"package": "OpenERP7.x",
			"type": 0,
			"price": 0,
			"version": "7.0.0-0059",
			"dname": "OpenERP 7.0",
			"desc": "OpenERP is an open source comprehensive suite of business applications including Sales, CRM, Project management, Warehouse management, Manufacturing, Accounting and Human Resources.",
			"name_ver": "OpenERP 7.0",
			"changelog": "1. Fixed an issue where customized modules could be lost after package upgrade.\r\n2. Fixed an issue where the database could not be backed up.",
			"link": "https:\/\/global.download.synology.com\/download\/spk\/OpenERP7.x\/7.0.0-0059\/OpenERP7.x-7.0.0-0059.spk",
			"pkg_name": "OpenERP7.x",
			"dname_enu": "OpenERP 7.0",
			"desc_enu": "OpenERP is an open source comprehensive suite of business applications including Sales, CRM, Project management, Warehouse management, Manufacturing, Accounting and Human Resources.",
			"thumbnail": [
				"http:\/\/global.download.synology.com\/download\/pkg_img\/OpenERP7.x\/7.0.0-0059\/thumb_72.png",
				"http:\/\/global.download.synology.com\/download\/pkg_img\/OpenERP7.x\/7.0.0-0059\/thumb_256.png"
			],
			"thumbnail_retina": [
				"http:\/\/global.download.synology.com\/download\/pkg_img\/OpenERP7.x\/7.0.0-0059\/thumb_256.png",
				"http:\/\/global.download.synology.com\/download\/pkg_img\/OpenERP7.x\/7.0.0-0059\/thumb_256.png"
			],
			"snapshot": [],
			"qinst": true,
			"qstart": true,
			"qupgrade": true,
			"start": true,
			"support_conf_folder": true,
			"conf_deppkgs": {
				"Python": {
					"dsm_max_ver": "5.0-9999",
					"pkg_min_ver": "2.7.8-0048"
				},
				"PythonModule": {
					"dsm_min_ver": "5.1-4977",
					"pkg_min_ver": "0001"
				}
			},
			"conflictpkgs": "OpenERP:OpenERP6.1",
			"depsers": "pgsql",
			"maintainer": "OpenERP",
			"maintainer_url": "https:\/\/www.openerp.com\/",
			"distributor": "Synology Inc.",
			"distributor_url": "http:\/\/www.synology.com\/",
			"thirdparty": true,
			"silent_install": true,
			"silent_upgrade": true,
			"silent_uninstall": true,
			"md5": "f0ad71fce139a78fc2bb901c77a378ba",
			"size": 66508800
		},{
			...
		}
	],
	"recommend": [
		"DownloadStation",
		"AudioStation",
		"PhotoStation",
		"VideoStation",
		"CloudStation",
		"NoteStation",
		"SurveillanceStation",
		"MediaServer"
	]
}</pre>