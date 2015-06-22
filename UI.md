# Requirements

* node (we recommend node v0.12.4 and to use [nvm](https://github.com/creationix/nvm))
* [grunt](http://gruntjs.com/getting-started)
* [bower](http://bower.io/)
* [yo](http://yeoman.io/learning/) (only needed to generate REST api out of RAML)

## Preperation

You need to have `node` installed on your system.
Install `grunt-cli`, `bower` and `yo` globally.
`npm install -g yo grunt-cli bower`
Change dir to `src/main/webapp` to install all dependend files using `npm` and 'bower'.
`npm install && bower install`

You can shorten this by calling `gradle setupUiDev`in the root folder. This task combines all these steps.

## Build UI
We use `grunt` to build and while developing the UI.
To prepare the UI use the `grunt` default task.
`grunt` or `grunt default`
This task compiles all necessary files and copies the files to `src/main/resources/static`

## Dev UI
While developing UI use
`grunt serve`
to start a tmp server which will serve the source files.

## Test UI
To start unit test.
`grunt test`