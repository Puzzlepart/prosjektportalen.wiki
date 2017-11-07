To upgrade, simply run `Upgrade.ps1` with arguments as described below. This will upgrade from any previous version to the latest release you downloaded.

_NB: Upgrading from a previous version of the project portal is not possible without a manual migration process. See [this article](https://github.com/Puzzlepart/prosjektportalen/wiki/How-to-migrate-from-an-older-version-of-PP-(before-2.x.x)-to-version-PP-2.x.x)._


## Upgrade.ps1

### Syntax
```powershell
Upgrade.ps1 [-Url <String>]
            [-AssetsUrl <String>]
            [-DataSourceSiteUrl <String>]
            [-GenericCredential <String>]
            [-Environment <String>]
```

### Parameters
Parameter|Type|Required|Description
---------|----|--------|-----------
|Url|String|True|URL for the root site.|
|AssetsUrl|String|False|URL for assets if you want to maintain assets in a separate site collection. Defaults to Url.|
|DataSourceSiteUrl|String|False|URL for data source if you want to maintain data sources in a separate site collection. Defaults to Url.|
|GenericCredential|String|False|Specify the name of a generic credential if you've set up one.|
|Environment|string|False|SharePoint environment. SharePointPnPPowerShell2013, SharePointPnPPowerShell2016 or SharePointPnPPowerShellOnline. Defaults to SharePointPnPPowerShellOnline|

### Example scenario

* Project portal is previously installed to Office 365 at https://mytenant.sharepoint.com/sites/pp
* You've downloaded the new release from Releases in this GitHub project
* You've unzipped the release to C:\temp\prosjektportalen-versionx
* You've started PowerShell and navigated to C:\temp\prosjektportalen-versionx

You can upgrade the project portal by running the Upgrade.ps1 script the following way:
```powershell
.\Upgrade.ps1 -Url https://mytenant.sharepoint.com/sites/pp
```
