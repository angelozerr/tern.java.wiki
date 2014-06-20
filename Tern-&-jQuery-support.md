[tern.js](http://ternjs.net/) provides the [jquery](https://github.com/marijnh/tern/blob/master/defs/jquery.json) JSON Type Definition which gives a support for [jQuery](http://jquery.com/).

After installing and converting your project as Tern Project (see [Tern-Eclipse-IDE](https://github.com/angelozerr/tern.java/wiki/Tern-Eclipse-IDE)), open Project Properties, click on **Tern / Modules** item and select the **jquery** tern JSON Type Definition : 

![Check jQuery Def](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_jQueryCheckDef.png)

After that you can benefit with jQuery completion on $ : 

![jQuery](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_jQueryCompletionOnDollar.png)

This feature is based only with just this simple JSON definition : 

	"jQuery": {
	    "!type": "fn(selector: string, context: frameElement) -> jQuery.fn",
	    "!url": "http://api.jquery.com/jquery/",
	    "!doc": "Return a collection of matched elements either found in the DOM based on passed argument(s) or created by passing an HTML string.",
	    ...

Completion works for jQuery method : 

![jQuery](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_jQueryCompletionOnOn.png)

This feature is based only with just this simple JSON definition : 

	"on": {
	        "!type": "fn(events: string, selector?: string, data?: ?, handler: fn(+jQuery.Event)) -> jQuery.fn",
	        "!url": "http://api.jquery.com/on/",
	        "!doc": "Attach an event handler function for one or more events to the selected elements."
	      },
	...

Tern is able to manage jQuery Event : 

![jQuery](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_jQueryCompletionOnEvent.png)

This feature is based only with just this simple JSON definition : 

	"Event": {
	      "!type": "fn(type: ?, props?: ?) -> +jQuery.Event",
	      "!url": "http://api.jquery.com/category/events/event-object/",
	      "!doc": "The jQuery.Event constructor is exposed and can be used when calling trigger. The new operator is optional.",
	      "prototype": {
	        "currentTarget":{
	          "!type": "+Element",
	          "!url": "http://api.jquery.com/event.currentTarget/",
	          "!doc": "The current DOM element within the event bubbling phase."
	        },
	...