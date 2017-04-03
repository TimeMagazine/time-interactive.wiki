## Shortcuts

The package.json has several shortcuts for building and deploying:

+ `npm run build` will compile `debug.js` with source mapping
+ `npm run minify` will compile the minified `script-min.js`
+ `npm run dryrun` will mock deploy your project. **Always** run this first. Make sure you're in the root directory of the project.
+ `npm run upload` will push to AWS. Make sure you're in the root directory of the project.
+ `npm run stage` will push to the AWS staging directory. Make sure you're in the root directory of the project.
+ `npm run deploy` will do all three

## Localhosts

Update your `/etc/hosts` to map `localhost` to `local.time.com`:

`127.0.0.1	local.time.com`

The just run `sudo python -m SimpleHTTPServer 80` somewhere upstream of the interactive to see it perform on a pseudo-time domain. (This is especially important for testing social buttons.)