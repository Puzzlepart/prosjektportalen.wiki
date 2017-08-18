Run Install.ps1 just like when [installing](https://github.com/Puzzlepart/prosjektportalen/wiki/Installation), but this time use the switches `SkipData` and `SkipDefaultConfig`.

NB: Upgrading from a previous version of the project portal is not possible without a manual migration process. 

# NB! Change from 2.1.0
Run `Upgrade.ps1` 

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

