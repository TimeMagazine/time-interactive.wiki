We are *extremely* lucky to be able to deploy interactives directly on our pages instead of `<iframes>`, making responsiveness to devices monumentally easier. But this is contingent on never interfering with the safety and performance of Time.com. Here are a few things to remember:

## Scope

As described in [[Getting Started]], your styles are all encased in the `id` if your interactive and the `.time-interactive` class. Make sure you keep all of your styling inside the default parent selectors in `styles.scss` unless you have a very good reason to be modifying a style outside of bounds:

	/* nothing outside of bounds */
	#my_great_app_2021.time-interactive {
		/* Everything here applies only to DOM elements within the interactive <div> */
		/* E.g., the following, while questionably wise, would not alter the text of an article */
		p {
			font-size: 120px;
		}
	}

## Selectors

