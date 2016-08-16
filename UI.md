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
We use `npm` to build and while developing the UI.
To prepare the UI use the `grunt` default task.
`npm run build` in the UI sub modules.

## Dev UI
While developing UI use
`npm run dev`
to start a tmp server which will serve the source files.
