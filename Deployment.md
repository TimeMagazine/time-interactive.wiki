## So How Do I Get it On the Page?

Time.com interactives live on a TIME S3 bucket and are bootstrapped onto pages with a Wordpress short code:
 
	[time-interactive id=<unique_id_of_interactive>]

The short code creates a ```<div>``` at its location in the page with the following markup:

	<div id="<unique_id_of_interactive>" class="time-interactive">
		<img src="http://time-static-shared.s3-website-us-east-1.amazonaws.com/interactives/<unique_id_of_interactive>/screenshot.png" class="screenshot" style="width:100%;">
	</div>

Second, it appends your compiled script to the page:

	<script type='text/javascript' src='http://time-static-shared.s3-website-us-east-1.amazonaws.com/interactives/<unique_id_of_interactive>/script-min.js'></script>

This is the extent of an interactive's purchase on the DOM at page load time. All further elements must be self-assembled from the script.

When the code you've written in `debug.js` is ready for deployment, pipe it through a minifier to a file named `script-min.js`. (This assumes you followed the [[Getting Started]] guide, which install `uglifyjs` for you.)

	browserify debug.js | uglifyjs > script-min.js

The beauty of the bundled scripts is that they can live anywhere when combined with the `index.html` file, which mimics the markup created by the short code.

## Uploading your files
Of course, you need to get your files onto the server for this to work. First, you need to get AWS permissions configured, **which requires being in the office or on VPN**. You can install the AWS command-line tool [a variety of ways](http://docs.aws.amazon.com/cli/latest/userguide/installing.html), but the easiest is probably this one, assuming you have pip.

	sudo pip install awscli

Then run `aws configure`, which [will prompt you](http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html#cli-quick-configuration) for several keys and parameters. Chris Wilson will provide these to you privately. 

Where you're ready to deploy, run the following command *from the directory of the interactive* using the `--dryrun` command, which just tests what would be uploaded. 

	aws s3 sync . s3://time-static-shared/interactives/name_of_interactive --exclude="*node_modules/*" --exclude="*.git/*" --exclude=".DS_Store" --dryrun 

No matter how confident you are, do not run this command without `--dryrun` the first time. You should see your files going to s3 like so:

	(dryrun) upload: src/styles.less to s3://time-static-shared/interactives/name_of_interactive/src/styles.less

If everything looks good, run that same command without `--dryrun` and you'll have deployed your app. It will the be publicly available at http://time-static-shared.s3-website-us-east-1.amazonaws.com/interactives/your_app_id

If you only need to upload one file, it's easier to use the `aws s3 cp` [command](http://docs.aws.amazon.com/cli/latest/reference/s3/cp.html), which works almost identically.

Now that you understand how to do it the hard way, go to [[Convenience Methods]] for some shortcuts for these commands.
