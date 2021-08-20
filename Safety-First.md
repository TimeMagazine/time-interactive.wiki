We are *extremely* lucky to be able to deploy interactives directly on our pages instead of `<iframes>`, making responsiveness to devices monumentally easier. But this is contingent on never interfering with the safety and performance of Time.com. Here are a few things to remember:

## Scope

As described in [[Getting-Started]], your styles are all encased in the `id` if your interactive and the `.time-interactive` class. Make sure you keep all of your styling inside the default parent selectors in `styles.scss` unless you have a very good reason to be modifying a style outside of bounds:

	/* nothing outside of bounds */
	#my_great_app_2021.time-interactive {
		/* All of your styles here will apply only to elements within the parent <div> of the interactive */
		/* For example, the following, while questionably wise, would not alter the text of an article */
		p {
			font-size: 120px;
		}
	}

### Selectors

All Time.com interactives should run inside the ```.time-interactive``` selector--that is, the class automatically assigned to the parent ```<div>```. They should not be messing with the DOM outside of this element without a specific reason to do so (such as tweaking a template).

To help with that, the object returned by `time-interactive` has a method called `_$` that only looks inside the current interactive element. 

One of the reasons we use LESS for stylesheets is that it allows us to easily wrap this class around all styles specific to the interactive, thus preventing them from screwing up the styling of the page. Likewise, *all jQuery selectors should start with .time-interactive.* Otherwise, there is a risk that an ID assigned to something inside the interactive will also appear elsewhere.
