DoneJS generators run when the user types `donejs add foo`. These are special generators used to add functionality to an application. One example of a generator is [donejs-cordova](https://www.npmjs.com/package/donejs-cordova). This guide will walk you through writing an example generator, donejs-foo.

# Create donejs-foo project

When the user types `donejs add foo` DoneJS will npm install the `donejs-foo` package. Any time you want to create a donejs generator simply give it a package name of **donejs-NAME** and registry it on NPM.