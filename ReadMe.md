# munki-ard-csv-enroll 

## Enroll computers from csv files and use ARD fields


This script enrolls computers using csv files to extract host enrolment options and matches ARD fields of the computer to some infos (included_manifests). Limited to 4 fields as there are only 4 available ARD fields.

The script will also create munki host Manifest file on the Host and then upload it to the munki_repo. Thus being able to use macOs "only" commands `defaults` or `PlistBuddy` and not depend on the server hosting the munki_repo.

It can be runned from ( the munki) bootstrappr as a script, as a postinstall script in a pkg, or directly from a computer and even as a nopkg in munki.

#### Last Update:

Added Cloudflare Option in case your munki_repo fqdn is managed  CF Zero Trust )

my munki repo now runs in a Docker Container with nginx.
I have tighten nginx settings, so that in only allows `managedsoftwareupdate` update and `curl`.


```
	# Check for valid Munki client user agents and curl
	if ($http_user_agent !~* "Darwin.*MachineConfiguration|managedsoftwareupdate|curl") {
    return 403;
    }
```
It means some Modifications in munki_repo and the script:

- Renamed `munki_repo/enrolltothejungle/index.php` to `munki_repo/enrolltothejungle/enroll.php`
- Added an empty file `munki_repo/check` for the url check. Because of the new nginx settings a file is needed for curl, otherwise it fails ( return a `404` instead of `202` answer )

#### 2021 update: 

I use this script for quite some time now ( 2019 ) and it works as expected
It works as a "Custom Command" in Mosyle. 
I use it as a post_install script for an Install-PKG of the Munkitools-DEP install within Mosyle. 
Works super fine and I use for all my (re)enroll-deployments. 

### Apple Remote Desktop fields

ARD fields can be usefull.

I use them to rapidly know host enrolment infos directly from a host (mainly Sal and/or MunkiReport Business Units & Groups),  

Or for sorting Computers in Remote Desktop or use ARD fields as munki conditions. 

For example, this is how I use the fields, to reflect host manifests.

- `ARD1_KEY` = "`BU_BusinessUnit`" # for example: `BU_CompanyOne` / BU_CompanyTwo
- `ARD2_KEY` = "`GP_Group`" # for example: `GP_Graphics`, `GP_Accounting`, etc ...
- `ARD3_KEY` = "`KD_Kind`" # for example: `KD_Client` / `KD_Server`, etc...
- `ARD4_KEY` = "`TP_Type`" # for example: `TP_VM` / `TP_VIP` etc....

`BU_CompanyOne`, `GP_Graphics`, `KD_Client`, `TP_VM` are munki's manifests names.


### CSV files

Why csv files ? 

Well I use csv files for inventory in wich I list all the computers and their informations. 
Basically, it was based on the DeployStudio csv model to import Computers. 
And csv files are Easy to maintain and modify.

### Script Workflow
- Extract HTTP authentication headers (from MDM profile or hardcoded values)
- Optional: Check Cloudflare Warp setup (if enabled, not used now, prefer using Cloudflare Token)
- Check munki_repo URL and enrolltothejungle URL availability
- Download CSV files from **munki_repo/enrolltothejungle** (HTTP) or USB volume
- Extract computer's munki settings from CSV
- Extract computer's jungle settings (SAL, MunkiReport URLs, keys) from CSV
- Configure host information (ComputerName, ARD fields)
- Configure munki `ManagedInstalls.plist` preferences
- Configure `MunkiReport.plist` preferences (if enabled)
- Configure `com.salsoftware.sal.plist` preferences (if enabled)
- Configure `com.apple.RemoteDesktop.plist` ARD fields
- Create/update munki host manifest (compares with existing if present)
- Upload host manifest to munki_repo
- Optional: Create AppleSetupDone file and/or reboot
- Clean up temporary files


## Script Usage

You need to edit the script options. See below for available options.
Copy the enrolltothejungle directory in your munki_repo.
Edit the csv files, and the script as needed.

When done, place the script in the bootstrappr packages folder and follow bootstrappr instructions.
Script can be run as a styandalone script, or postinstall script in a package.

## Configuration Options

### Host Identity & ARD Fields
|Option|Default|Values|Dependencies|Description|
|------|-------|------|------------|-----------|
|`host_Id_Choice`|`"SN"`|`SN\|MAC\|CN`|-|Host's manifest name in Munki (Serial Number, MAC Address, or ComputerName)|
|`host_display_name_Choice`|`"CN"`|`SN\|MAC\|CN`|-|Display name in the host manifest|
|`BU_ARD_Choice`|`"ARD1"`|`ARD1-4`|-|ARD field used to match SAL/MunkiReport keys|
|`GP_ARD_Choice`|`"ARD2"`|`ARD1-4`|-|ARD field used for Group matching|
|`AppleSetupDone`|`"1"`|`0\|1`|-|Create `/var/db/.AppleSetupDone` file|

### Munki Configuration
|Option|Default|Values|Dependencies|Description|
|------|-------|------|------------|-----------|
|`DomainName`|`"hq.example.com"`|string|-|Domain name for host configuration|
|`MUNKI_REPO_URL`|`"http://munki.${DomainName}"`|URL|-|Munki repository URL|
|`reset_manifest`|`0`|`0\|1`|-|Reset host manifest in repo (1) or update existing (0)|
|`munki_bootstrap`|`0`|`0\|1`|-|Bootstrap munki at first boot|
|`reboot_after_enroll`|`0`|`0\|1`|-|Reboot after enrollment completion|

### Authentication & Security
|Option|Default|Values|Dependencies|Description|
|------|-------|------|------------|-----------|
|`munki_use_profile_for_AdditionalhttpHeaders`|`1`|`0\|1`|If `1`: profile must exist|Extract auth from MDM profile (1) vs hardcode (0)|
|`munki_profile_identifier`|`"com.oemden.munkiExtraSettings"`|string|Above = `1`|MDM profile identifier containing auth headers|
|`munki_http_basic_auth`|commented|string|Above = `0`|HTTP Basic auth header (hardcoded)|
|`cf_access_client_id`|commented|string|Above = `0`|Cloudflare Access Client ID (hardcoded)|
|`cf_access_client_secret`|commented|string|Above = `0`|Cloudflare Access Client Secret (hardcoded)|

### Cloudflare Options
|Option|Default|Values|Dependencies|Description|
|------|-------|------|------------|-----------|
|`check_for_cloudflare`|`0`|`0\|1`|If `1`: Warp setup required|Enable Cloudflare Warp status checks|
|`cf_team_Name`|`"my_cf_team"`|string|Above = `1`|Cloudflare team name|
|`check_max_duration`|`"30"`|number|Above = `1`|Maximum check duration in seconds|
|`cf_warp_profile_check`|`1`|`0\|1`|check_for_cloudflare = `1`|Verify Warp profile installation|
|`cf_warp_profile_identifier`|`"cloudflare_warp"`|string|Above = `1`|Warp profile identifier|

### CSV Configuration
|Option|Default|Values|Dependencies|Description|
|------|-------|------|------------|-----------|
|`csv_field_SEPARATOR`|`";"`|string|-|CSV field separator|
|`csv_value_SEPARATOR`|`" "`|string|-|Multiple values separator in CSV fields|
|`csv_METHOD`|`"HTTP"`|`HTTP\|USB`|-|CSV source: HTTP download or USB volume|
|`USB_Volume`|`"bootstrap"`|string|csv_METHOD = `USB`|USB volume name containing CSV files|

### Debug Options
|Option|Default|Values|Dependencies|Description|
|------|-------|------|------------|-----------|
|`echoDebug`|`0`|`0\|1`|-|Enable verbose debug output|

⚠️ **Security Note**: When profile extraction is enabled (`munki_use_profile_for_AdditionalhttpHeaders=1`), any hardcoded authentication values are reset to ensure the profile takes precedence.

📖 **For detailed configuration guidance**, see [CONFIGURATION.md](CONFIGURATION.md)

## Background History

Script was originally used in Deploy Studio Enroll and/or Deploy Workflows. It has worked seamlessly since 2015.

I called it **"Deploy To The Jungle"**, the jungle being: munki, munki-report, sal, reposado...

Munki was sitting in Deploy Studio subfolder on a OsXserver.
That way, Deploy Studio Workflows could write hosts manifests in munkiRepo during enrolment using native macOs commands.

I rewrote the script, so it can live alone. It now gets csv files directly from munki_repo, and does not rely anymore on DeployStudio.

Also as the repo was living on a mac Os X Server I could call mac commands [defaults, plistbuddy] right from the repo's host. The actual script now create the manifest on the clients, and uploads it to the repo which can now be hosted on Any web server no matter the Munki repo host System.