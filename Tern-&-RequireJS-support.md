[tern.js](http://ternjs.net/) provides the [requirejs](https://github.com/marijnh/tern/blob/master/plugin/requirejs.js) tern plugin which gives a support for [RequireJS](http://requirejs.org/).

After [installing](Installation-Update-Site) and [converting your project as Tern Project](https://github.com/angelozerr/tern.java/wiki/Tern-Eclipse-IDE#convert-to-tern-project), go at [Tern project property](Tern-Project-Properties), click on **Tern / Modules** item and select the **requirejs** tern plugin : 

![Check RequireJS PLugin](images/EclipseIDE_RequireJSCheckPlugin.png)

After that you can benefit with require.js completion for require object as well as on other variables and methods provided by RequireJS: 

![Completion for RequireJS](images/EclipseIDE_RequireJSCompletionOnRequireJS.png)

You have completion too for object literal properties : 

![Completion for RequireJS](images/EclipseIDE_RequireJSCompletionOnRequireJSConfig.png)

When you apply completion, it generates a property key/value :

![Completion for RequireJS](images/EclipseIDE_RequireJSCompletionOnRequireJSConfigApply.png)