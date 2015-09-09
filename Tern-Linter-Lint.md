# Tern & Validation

[tern-lint](https://github.com/angelozerr/tern-lint) provides the [lint.js](https://github.com/angelozerr/tern-lint/blob/master/lint.js) Tern plugin which is enable to validate your JS files. Please note, that this lint.js is experimetal.

Please read [Validation Rules](https://github.com/angelozerr/tern-lint/wiki/Validation-Rules) to know what this tern lint is able to validate.

After [installing](Installation-Update-Site) and [converting your project as Tern Project](Tern-Eclipse-IDE#convert-to-tern-project), go at [Tern project property](Tern-Eclipse-IDE#tern-project-properties), you can check the **lint** plugin. 

![Check Lint Plugin](images/EclipseIDE_LintCheckPlugin.png)

# Validation sample with browser

In the following sample, we have checked **browser** tern definition : 

![Check browser Def](images/EclipseIDE_BrowserCheckDef.png)

Here sample validation with `document#getElementById`. If you use known property :

	var elt = document.getElementById('myId');

you will see no warnings :   

![Lint no warnings](images/EclipseIDE_LintJSEditorNoWarnings.png)

If you use unknown property :

	var elt = document.getElementByIdXXX('myId');

you will see the *Unknown property 'getElementByIdXXX'* warning :  

![Lint warnings](images/EclipseIDE_LintJSEditorWarnings.png)


# Validation sample with YUI

Validation works too with Tern plugin. In the following sample, we have checked **YUI** tern plugin : 

![Check YUI plugin](images/EclipseIDE_LintAndYUICheckPlugin.png)

Here sample validation with `YUI()#use`. If you use known property :

	YUI().use('node', function(Y) {
		Y.
	});

you will see no warnings :   

![Lint no warnings with YUI](images/EclipseIDE_LintJSEditorNoWarningsWithYUI.png)

You can notice, that completion is available for the Y instance.

If you use unknown property :

	YUI().useXXX('node', function(Y) {
		Y.
	});


you will see the *Unknown property 'useXXX'* warning :  

![Lint warnings with YUI](images/EclipseIDE_LintJSEditorWarningsWithYUI.png)

You can notice, that completion is not available for the Y instance.

# Validate with JSDoc

Please read [here](Tern-&-JSDoc-support#Validation)