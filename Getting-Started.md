## Installation
We'll assume you have [installed Node](http://nodejs.org/). You can then install the Time Interactive repo like so:

`npm install -g time-interactive`

(Note: You shouldn't have to use `sudo` to use the `-g` (global) flag. If you do, see this [article](http://timonweb.com/posts/install-npm-packages-without-sudo/)).

## Bootstrapping projects
The `time-interactive` command runs a script called [`generate`](bin/generate.js) that creates a new skeleton project. It takes two command-line arguments: The unique id of the interactive and the directory to which it should install.

`time-interactive my_test_app ./apps`
`cd my_test_app && npm install`

By default, if the second argument is missing, the script creates a new folder in the current directory.

This script creates a handful of files:

+ `debug.js` is your main file for writing client-side Javascript with the help of Node-style `require()` statements. You'll see some default code in there to get you started.
+ `index.html` is an HTML file for previewing your app after it is bundled.
+ `package.json` is a set of instructions for Node and Browserify, including transforms that Browserify needs to correctly include LESS and CSV files in the interactive.
+ `src/styles.less` is the stylesheet for this interactive, using the [LESS](http://lesscss.org/) dynamic style sheet language.
+ `src/base.html` is the app-specific HTML for this interactive. By default, it's only a headline and introduction.
+ `screenshot.png` is the image that is loaded by default and then overwritten when the interactive loads. The default is an 800x1 white image.
+ `webpack` is a directory of Webpack configuration files you probably don't need to mess with.