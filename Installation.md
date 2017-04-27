# Installation using the installation script
Unpackage the installation package. 

In the installation package you'll find:
* Install.ps1
* SearchConfiguration_tenant.xml
* SetupSearchSchemaOnPrem.ps1

# Install.ps1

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

### Example 1 - Installating to SharePoint with default configuration and data
```powershell
PS:> .\Install.ps1 -Url [URL] -AssetsUrl [URL] -DataSourceSiteUrl [URL] -Language 1044 -GenericCredential [Credential] -Environment SharePoint2013
```

### Example 2 - Installating to SharePoint Online with default configuration and data
```powershell
PS:> .\Install.ps1 -Url [URL] -AssetsUrl [URL] -DataSourceSiteUrl [URL] -Language 1044 -GenericCredential [Credential] -Environment SharePointOnline
```

### Example 3 - Installating to SharePoint without default configuration and data
```powershell
PS:> .\Install.ps1 -Url [URL] -AssetsUrl [URL] -DataSourceSiteUrl [URL] -Language 1044 -GenericCredential [Credential] -Environment SharePointOnline -SkipData -SkipDefaultConfig
```

# Manual configuration
Some search settings needs to be manually set up at Web Application or Tenant level.

## SharePoint Online
Upload `SearchConfiguration_tenant.xml` in SharePoint Admin.

## SharePoint 2013
Run the script `SetupSearchSchemaOnPrem.ps1`