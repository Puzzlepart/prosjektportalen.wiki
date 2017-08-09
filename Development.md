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
Cleans `lib` and `dist`
#### copy:assets:lib
Copies compilable assets from `src` to `lib`
#### copy:assets:dist
Copies static assets from `src` to `dist`
#### build:lib
Builds the lib
#### build:jsonresources
Converts `.resx` to `.json`
#### build:theme
Converts `.spcolor` to `.spcolor.styl`
#### copy:pnp
Copies resources needed by PnP
#### stamp-version
Stamps version from `package.json`
#### build:pnp
Builds PnP files

### default.js
#### default
Runs the following tasks in sequence
* clean
* build:theme
* build:jsonresources
* build:pnp
* package

### lint.js
#### lint:ts
Lints your TypeScript files

### package.js
#### package:code
Packages your TypeScript using Webpack and Babel

#### package:styles
Packages your .styl files

#### package
Runs both `package:code` and `package:styles`

### watch.js
#### watch
Watches your assets files for changes.