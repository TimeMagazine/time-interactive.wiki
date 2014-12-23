The TIME interactives team aspires to write clean, exciting Javascript that is a joy to work with and improve. To that end, there are some rules that Chris would like his minions to follow.

##ids
Each project has a unique id that is both the name of its Git repository and the id of the `<div>` where the interactive will self-assemble. There are a few conventions for these:
+ **All words are separated with underscores, not hyphens.** Besides consistency, this allows us to use the dot prefix when the id inevitably ends up as a property of an object.
+ **Be descriptive and precise**. `hr83_2014_votes` is much better than `congress_votes` or even `congress_budget_votes` (unless you are, in fact, building an app that visualizes every congressional vote in history). 
+ **Don't use words like "interactive" or "app" or "viz."** We already know that's what you're building, so use the space to tell me what it's about. "Map" and "chart" are okay at the end of the id string, particularly if there's another app about the same topic told with a different visualization type.