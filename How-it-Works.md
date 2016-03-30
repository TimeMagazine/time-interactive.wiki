## Your Basic Project

When you run `time-interactive my_test_app ./apps`, you'll see that it creates a folder called `my_test_app` in the `apps` directory (which it will also create if such a directory doesn't exist). That new folder includes a `debug.js` that looks, in part, like this:

	/*global require,jQuery,$,console*/

	// require what you need up top. You can also use this space for any code that does NOT need the DOM present in order to load
	var time = require('time-interactive');

	// All of your DOM-sensitive javascript goes in the time_interactive function below. It will be executed at the appropriate time. 
	// It will be passed the `$` shorthand for `jQuery` plus an interactive helper object

	time("#test_app", function($, interactive) {
		"use strict";
		var _$  = interactive._$;		// _$ will only find elements inside the current el.

		//CSS
		require("./src/styles.less");

		//MARKUP
		$(require("./src/base.html")({
			headline: "Headline",
			intro: "Introduction goes here."
		})).appendTo(interactive.el);		

		// your code here

	}, false); // change this last param to true if you want to skip the DOM checks

If you look inside `index.html`, however, you'll see that it references a file called `script.js`, which does not exist in the repo. That's because you need to run the Browserify command to take the highly modular, clean code from `debug.js` and compile it into a single file:

	browserify debug.js > script.js

That command uses the [node-lessify](https://www.npmjs.org/package/node-lessify) module that Chris Wilson maintains to compile the LESS syntax in `styles.less` into valid CSS and wrap it in Javascript that appends that CSS to the DOM at run time. This will happen automatically when you run the `browserify` command inside the `my_test_app` directory.

Once you've compiled that script, you can preview the app by opening `index.html`. It is recommended that you do so on a local server instead of via the `file://` schema. It's particularly useful to edit your `/etc/hosts` file to point `local.time.com` to the `localhost` so that you can test your interactives from the time.com domain. To do so, run this one time: `sudo nano /etc/hosts`

## The `interactive` object

Use of the `time()` function is not strictly necessary for an app, but it's very lightweight and comes with a few handy properties:

+ `version`: The version of this module you're running
+ `el`: The top-level DOM element of the app
+ `_$`: A jQuery selector that only looks inside the interactive's top-level `div` element. `_$(selector)` is shorthand for `$(interactive.el).find(selector)` 
+ `width`: A *function* that, when invoked (e.g., `interactive.width()`) return the width of the parent element at that time
+ `height`: Same as above for the height
+ `page_width`: the width of the entire page,
+ `page_height`: the height of the entire page
+ `aspect_ratio`: page ratio (w/h), useful for adjusting for wide desktops vs tall phones,
+ `params`: Object with any key-value parameters from the WP shortcode (see below)
+ `is_touch_device`: a boolean that tells you whether you're on a touch screen
