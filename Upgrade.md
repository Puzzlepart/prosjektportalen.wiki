To upgrade, simply run `Upgrade.ps1` with arguments as described below. This will upgrade from any previous version to the latest release you downloaded.

_NB: Upgrading from a previous version of the project portal is not possible without a manual migration process. See [this article](https://github.com/Puzzlepart/prosjektportalen/wiki/How-to-migrate-from-an-older-version-of-PP-(before-2.x.x)-to-version-PP-2.x.x)._


## Upgrade.ps1

### Syntax
```powershell
Upgrade.ps1 [-Url <String>]
            [-AssetsUrl <String>]
            [-DataSourceSiteUrl <String>]
            [-SkipAssets <switch>]
            [-SkipThridParty <switch>]
            [-SkipLoadingBundle <switch>]
            [-GenericCredential <String>]
            [-UseWebLogin <switch>]
            [-CurrentCredentials <switch>]
            [-Environment <String>]
```

### Parameters
Parameter|Type|Required|Description
---------|----|--------|-----------
|Url|String|True|URL for the root site.|
|AssetsUrl|String|False|URL for assets if you want to maintain assets in a separate site collection. Defaults to Url.|
|DataSourceSiteUrl|String|False|URL for data source if you want to maintain data sources in a separate site collection. Defaults to Url.|
|SkipAssets|switch|False|Skip the deployment of assets if already upgraded. Needed when upgrading multiple site collections. Upgrade Assets on first Site Collection, and use this parameter on the following Site Collections. |
|SkipThridParty|switch|False|Skip upgrading third party scripts. In case you have installed third party scripts previously. |
|SkipLoadingBundle|switch|False|Do you want to handle PnP libraries and PnP PowerShell without using bundled files? If this switch is used, you need to download and install appropriate release of PnP PowerShell yourself. See https://github.com/SharePoint/PnP-PowerShell/releases|
|GenericCredential|String|False|Specify the name of a generic credential if you've set up one.|
|UseWebLogin|switch|False|Use Web Login to connect to SharePoint. Useful for e.g. ADFS environments and forms based login. |
|CurrentCredentials|switch|False|Use the credentials of the current user to connect to SharePoint. Useful e.g. if you install directly from the server. |
|Environment|string|False|SharePoint environment. SharePointPnPPowerShell2013, SharePointPnPPowerShell2016 or SharePointPnPPowerShellOnline. Defaults to SharePointPnPPowerShellOnline|

## Examples

### Example 1 - Upgrading on SharePoint Online with default settings

* Project portal is previously installed to Office 365 at https://mytenant.sharepoint.com/sites/pp
* You've downloaded the new release from Releases in this GitHub project
* You've unzipped the release to C:\temp\prosjektportalen-versionx
* You've started PowerShell and navigated to C:\temp\prosjektportalen-versionx

You can upgrade the project portal by running the Upgrade.ps1 script the following way:
```powershell
PS:> .\Upgrade.ps1 -Url https://mytenant.sharepoint.com/sites/pp
```
