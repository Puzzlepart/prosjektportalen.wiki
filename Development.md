# Development
## Build
This project is built using `npm` and `gulp`. Before you start make sure you have the latest version of npm. This project has been tested with npm 3.10.10 and newer. The quickest way to install or update npm is to install [node.js](https://nodejs.org/en/)

In order to build the project, you need to have `gulp` globally available.

You can install gulp globally with `npm`

```powershell
npm install gulp -g
```

Once nodejs is installed, open a command prompt in the directory where you have cloned this project, e.g. c:\code\prosjektportalen and execute the following

    npm install

Now you need to create your own `settings.js` in the folder `.tasks`. Use the `settings.sample.js` as a base. This file is used with the `gulp watch` task in conjuction with Live Reload. You can leave the values in this file blank.

Once this has completed, execute the following to build the project (using the default task)

    gulp 

The resulting build can be found under /dist

## Create a new version
* all development to be done on the dev-branch or feature branches
* dev-branch: Update version number in package.json, e.g. to "1.9.9" and commit and push
* create a PR to merge dev-branch into master
* master-branch: pull to get the latest and 
* master-branch: tag the branch with the version, e.g. git tag -a v1.9.9 -m "v1.9.9"
* master-branch: Push the tags, e.g. git push --tags

## Gulp tasks
### @configuration.js
Configuration for all gulp tasks.

### @setting.js
Environment setting etc. Base it on @settings.sample.js

### build.js
#### clean
Cleans `lib`, `_templates` and `dist`

#### copyResourcesToLib
Copies resources from `src` to `lib`

#### copyAssetsToDist
Copies static assets from `src` to `dist`

#### buildLib
Builds the lib

#### buildJsonResources
Converts `.resx` to `.json` using gulp-resx2

#### buildTheme
Converts `.spcolor` to `.spcolor.styl` using gulp-spcolor-stylus

#### copyPnpTemplates
Copies PnP templates

#### copyPnpRootTemplate
Copies root PnP template

#### copyResourcesToAssetsTemplate
Copies root PnP template

#### copyThirdPartyLibsToTemplate
Copies root PnP template

#### stampVersionToTemplates
Stamps version from `package.json` to templates

#### stampVersionToDist
Stamps version from `package.json` to dist

#### buildPnpTemplateFiles
Builds PnP template files

### default.js
#### default
Runs `release`

### release.js
#### release
Runs the following tasks in sequence: `clean`, `buildJsonResources`, `tsLint`, `packageProd`, `buildPnpTemplateFiles`, `copyBuild`, `copyManualConfig`, `copyScripts`, `copyLicense`, `stampVersionToDist`, `zipDist`

### lint.js
#### tsLint
Lints your TypeScript files

### package.js

#### packageCode
Packages your TypeScript using Webpack and Babel

#### packageCodeEval
Packages your TypeScript using Webpack and Babel (eval source-map, tidy bit quicker than watch)

#### packageCodeMinify
Packages your TypeScript using Webpack and Babel (minified JS bundle, 2-3 min build time)

#### packageStyles
Packages your .styl files

#### package
Runs `copyAssetsToDist`, `packageCode` and `packageStyles`

#### packageProd
Runs `copyAssetsToDist`, `packageCodeMinify` and `packageStyles` (minified JS bundle, 2-3 min build time)

### watch.js
#### watch
Watches your assets files for changes.

#### watchEval
Watches your assets files for changes (eval source-map, tidy bit quicker than watch)

#### watchProd
Watches your assets files for changes (minified JS bundle, 2-3 min build time)