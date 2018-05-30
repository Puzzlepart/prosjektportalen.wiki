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

Now you need to create your own `@env.js` in the folder `.tasks`. Use the `@env.sample.js` as a base. This file is used with the `gulp watch` task in conjuction with Live Reload. You can leave the values in this file blank.

Once this has completed, execute the following to build the project (using the default task)

    npm run release 

The resulting build can be found under /dist, and a packaged zip under /release.

## Watch
`gulp watch` will start listening to changes to `.js` and `.css` files with `default` environment from the the @env.js file under /.tasks.

```javascript
'use strict';
module.exports = {
    default: {
        siteUrl: "",
        username: "",
        password: "",
    }
}
```

You can add as many environments as you want to the @env.js file.

The environment is selected using `--env`.

Example:

`gulp watch --env abc`

### Minified build
Use `--minify` to minify the `.js` files.

Example:

`gulp watch --env abc --minify`



## Create a new version
Create a new minor version
```powershell
npm version minor
```

Create a new patch version
```powershell
npm version patch
```

`npm run release` will be run automatically after a `npm version` update through the NPM script `postversion`.