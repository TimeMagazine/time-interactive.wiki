## Your Basic Project

When you run `time-interactive my_test_app ./apps`, you'll see that it creates a folder called `my_test_app` in the `apps` directory (which it will also create if such a directory doesn't exist). That new folder includes a `debug.js` that looks, in part, like this:

	// require what you need up top. You can also use this space for any code that does NOT need the DOM present in order to load
	var time = require('time-interactive');
	require("./src/styles.less"); // this goes outside the callback since otherwise the interactive sometimes fires before the CSS is fully loaded

	// All of your DOM-sensitive javascript goes in the callback to the `time` function. It will be executed at the appropriate time. 

	time("my_test_app", function(interactive) {
		interactive.el.innerHTML = require("./src/base.html")();

		// all your code here
	}, true);

If you look inside `index.html`, however, you'll see that it references a file called `script.js`, which does not exist in the repo. That's because you need to run the Webpack command to take the highly modular, clean code from `debug.js` and compile it into a single file.

Every interactive comes with the Webpack configuration files present, so all you need to do is invoke the build process through the shortcuts in `package.json`:

	npm run build #generate script.js
	npm run minify #generate script-min.js

The Webpack configuration files contain a variety of loaders that allow you to require your CSS, LESS, SASS, HTML, CSV and JSON files as though they were modules and have them appended to the DOM or baked into the code as relevant.

Once you've compiled that script, you can preview the app by opening `index.html`. It is recommended that you do so on a local server instead of via the `file://` schema. It's particularly useful to edit your `/etc/hosts` file to point `local.time.com` to the `localhost` so that you can test your interactives from the time.com domain. To do so, run this one time: `sudo nano /etc/hosts`

## The `interactive` object

Use of the `time()` function is not strictly necessary for an app, but it's very lightweight and comes with a few handy properties:

+ `version`: The version of this module you're running
+ `el`: The top-level DOM element of the app
+ `width`: A *function* that, when invoked (e.g., `interactive.width()`) return the width of the parent element at that time
+ `height`: Same as above for the height
+ `params`: Object with any key-value parameters from the WP shortcode (see below)
+ `is_touch_device`: a boolean that tells you whether you're on a touch screen
