# Dependencies

We'll assume you have [installed Node](http://nodejs.org/). You'll then need two global dependencies, [`bundle-module`](https://www.npmjs.com/package/bundle-module) and [`time-interactive`](https://github.com/TimeMagazine/time-interactive):

	npm install -g bundle-module
	npm install -g TimeMagazine/time-interactive

(Note: You shouldn't have to use `sudo` to use the `-g` (global) flag. If you do, see this [article](https://johnpapa.net/node-and-npm-without-sudo/)).

# Generating an Interactive

When globally installed, the module will bootstrap a project with the id you provide:

	time-interactive [project_id]

**By convention, all interactives are lowercase with hyphens.** There is no namespace, so they should be descriptive and unique. Years make for good descriptive elements, in case you made the same thing last year and have forgotten. This with be the `id` of a `div` in which the interactive lives, so it must be [HTML5 compliant](https://html.spec.whatwg.org/multipage/dom.html#the-id-attribute).

If the script detects an existing `time-interactive` project in the local directory by that name with an older version of `time-interactive`, it will ask you if you want to update it, which will update dependencies and any improvements to the transpilation we might have made.

## How It Gets Deployed

We have a dedicated WordPress shortcode called `time-interactive` that can be placed in the body of any standard article at the desired location, like so:

	[time-interactive id=my_great_app_2021]

This shortcode generates just a small amount of markup:

    <div id="my_great_app_2021" class="time-interactive">
    	<img src="//assets.time.com/interactives/my_great_app_2021/screenshot.png" class="screenshot" style="width:100%;">
    </div>
    <script defer type="text/javascript" src="//assets.time.com/interactives/my_great_app_2021/script-min.js"></script>

That's all! Everything you develop will self-assemble and build itself inside this div, removing the screenshot in the process. By default, this screenshot is included as 1px-tall white line, but it's a good idea to eventually include a high-quality screenshot just in case the JavaScript doesn't load. Note that interactives are deferred in loading so as not to interfere with ads and everything else.

## Developing the Interactive

There are three main files that are often all that you need:

+ `debug.js`: Where all of your JavaScript lives.
+ `src/styles.scss`: All of your styling. It is automatically nested in a selector with the id you provided and the `.time-interactive` class, meaning everything inside will only apply to the interactive.
+ `src/base.html`: Any markup you need hard-coded.

The `.time-interactive` class, which is automatically added by the short code, also contains some base styles in `src/time-interactive.scss`. While you can edit it if you really must, you can easily override it in `styles.scss`. We welcome all PRs for the base styling.

When you bootstrap a project, it also includes an `index.html` and `embed.html` that load the source-mapped and minified versions of your interactive, respectively. There are also empty directories for `code`, mean for calculations you need to make during development, and `docs`, for any public-domain source material you want to put somewhere where you can locate it.

## Workflow

By default, the `debug.js` file will load the style sheets and, when the page is ready, place them on the page and assemble anything you have in `base.html`. It also imports three very common (and small) [d3.js](https://d3js.org/) functions: `select`, `selectAll`, and `event`. These are for your convenience. 

You can install any Node dependencies you like, bearing in mind that not every Node module is intended to work in the browser or properly shimmed. It is **highly** recommended that your `import` only the functions you'll want. While Webpack will ideally use [tree shaking](https://webpack.js.org/guides/tree-shaking/) to eliminate unused functions in an external library, it's good practice to use Python import conventions.

It is also supremely important that any third-party modules installed from [NPM](https://www.npmjs.com/) be mature, vetted and properly licensed. In a vast number of cases, the function you need is already in D3 somewhere.

For anything you install, either for pre-production calculations or inclusion in the client code, make sure to save it to `package.json` for future reference and builds. E.g.

	npm install node-nlp --save-dev # Maybe you need to run a little natural-language processing on some text ahead of time
	npm install fast-levenshtein --save-prod # And you need a fast implementation of Levenshtein distance in the interactive for when users enter text.



