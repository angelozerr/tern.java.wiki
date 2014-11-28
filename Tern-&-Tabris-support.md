[tern-tabris](https://github.com/angelozerr/tern-tabris) provides the [tabris](https://github.com/angelozerr/tern-tabris/tabris.js) Tern plugin which gives a support for [tabris.js - native apps in JavaScript](https://github.com/eclipsesource/tabris-js).

After installing and converting your project as Tern Project (see [Tern-Eclipse-IDE](Tern-Eclipse-IDE)), open Project Properties, click on **Tern / Modules** item and select the **travis.js** tern plugin (**EcmaScript5** tern plugin must be selected too) : 

![Check Tabris Plugin](images/EclipseIDE_TabrisCheckPlugin.png)

# Completion

After that you can benefit with [tabris.js - native apps in JavaScript](https://github.com/eclipsesource/tabris-js) completion : 

![Tabris Completion](images/EclipseIDE_TabrisCompletion.png)

The `this` of function listener is recognized as tabris widget : 

![Tabris this Completion](images/EclipseIDE_TabrisCompletionOnThis.png)

The widget get method waits a parameter name which returns a value. For instance 

 * get('text') returns a string : 

![Tabris get text Completion](images/EclipseIDE_TabrisCompletionGetText.png)

 * get('bounds') returns a bounds object : 

![Tabris get bounds Completion](images/EclipseIDE_TabrisCompletionGetBounds.png)

# Lint

You can validate your tabris code by using the tern plugin lint. After checking the lint plugin, you can see error :

 * for invalid argument: 

![Invalid argument lint](images/EclipseIDE_TabrisLintGetInvalidArgument.png)

 * or unknown property: 
 
![Unknown property lint](images/EclipseIDE_TabrisLintGetUnknownProperty.png)

# Hover

![Tabris hover](images/EclipseIDE_TabrisHover.png)