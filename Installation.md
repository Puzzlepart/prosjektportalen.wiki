# Installation using the installation script

## Syntax
```powershell
Install.ps1 [-Url <String>]
            [-AssetsUrl <String>]
            [-DataSourceSiteUrl <String>]
            [-Language <int>]
            [-GenericCredential <String>]
            [-SkipData <switch>]
            [-SkipDefaultConfig <switch>]
            [-Environment <String>]
```

## Parameters
Parameter|Type|Required|Description
---------|----|--------|-----------
|Url|String|True|URL for the root site.|
|AssetsUrl|String|False|URL for assets. Defaults to Url.|
|DataSourceSiteUrl|String|False|URL for data source. Defaults to Url.|
|Language|int|False|Language.|
|GenericCredential|String|False|Specify the name of a generic credential if you've set up one.|
|SkipData|switch|False|Skip the deployment of default data items (tasks, documents etc).|
|SkipDefaultConfig|switch|False|Skip deployment of default configuration items.|
|Environment|string|False|SharePoint environment. SharePoint2013 or SharePointOnline.|
## Examples

### Example 1
```powershell
PS:> Add-PnPContentType -Name "Project Document" -Description "Use for Contoso projects" -Group "Contoso Content Types" -ParentContentType $ct
```
This will add a new content type based on the parent content type stored in the $ct variable.

# Manual configuration
To do