# Tern & Validation

[tern-lint](https://github.com/angelozerr/tern-lint) provides the [lint.js](https://github.com/angelozerr/tern-lint/blob/master/lint.js) Tern plugin which is enable to validate your JS files. Please note, that this lint.js is experimetal.

Please read [Validation Rules](https://github.com/angelozerr/tern-lint/wiki/Validation-Rules) to know what this tern lint is able to validate.

After installing and converting your project as Tern Project (see [Tern-Eclipse-IDE](https://github.com/angelozerr/tern.java/wiki/Tern-Eclipse-IDE)), you can check the **lint** plugin. 

![Check Lint Plugin](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_LintCheckPlugin.png)

# Validation sample with browser

In the following sample, we have checked **browser** tern definition : 

![Check browser Def](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_BrowserCheckDef.png)

Here sample validation with `document#getElementById`. If you use known property :

	var elt = document.getElementById('myId');

you will see no warnings :   

![Lint no warnings](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_LintJSEditorNoWarnings.png)

If you use unknown property :

	var elt = document.getElementByIdXXX('myId');

you will see the *Unknown property 'getElementByIdXXX'* warning :  

![Lint warnings](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_LintJSEditorWarnings.png)


# Validation sample with YUI

Validation works too with Tern plugin. In the following sample, we have checked **YUI** tern plugin : 

![Check YUI plugin](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_LintAndYUICheckPlugin.png)

Here sample validation with `YUI()#use`. If you use known property :

	YUI().use('node', function(Y) {
		Y.
	});

you will see no warnings :   

![Lint no warnings with YUI](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_LintJSEditorNoWarningsWithYUI.png)

You can notice, that completion is available for the Y instance.

If you use unknown property :

	YUI().useXXX('node', function(Y) {
		Y.
	});


you will see the *Unknown property 'useXXX'* warning :  

![Lint warnings with YUI](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_LintJSEditorWarningsWithYUI.png)

You can notice, that completion is not available for the Y instance.