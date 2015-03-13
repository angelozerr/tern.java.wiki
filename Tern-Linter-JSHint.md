# Tern Validation with JSHint

[tern-jshint](https://github.com/angelozerr/tern-jshint) provides the [jshint.js](https://github.com/angelozerr/tern-jshint/blob/master/jshint.js) Tern plugin which is enable to validate your JavaScript files with JSHint.

After installing and converting your project as Tern Project (see [Tern-Eclipse-IDE](https://github.com/angelozerr/tern.java/wiki/Tern-Eclipse-IDE)), you can check the `JSHint` plugin. 

![Check JSHint Plugin](images/EclipseIDE_JSHintCheckPlugin.png)

or go at `Tern / Validation / JSHint` and click on `Enable` checkbox.

After that your JavaScript files are validate with JSHint : 

![JSHint sample](images/EclipseIDE_JSHintSample.png)

# JSHint Preferences : 

You can configure JSHint with UI project property page `Tern / Validation / JSHint`. 

There are 2 means to configure JSHint : 

 * **config** : it stores the JSHint configuration in the `.tern-project`.
 * **configFile** : it uses a JSHint config from a selected `.jshintrc` file.

## config

After checked the `Enable` checkbox, a treeview displays JSHint option that you can update : 

![Check JSHint Plugin](images/EclipseIDE_JSHintPreferencesConfig.png)

This configuration is saved inside `.tern-project`.

## configFile

If you prefer using a `.jshintrc` file (which must be stored in your project), check the `Use config files` checkbox and click on `Browse` button to select the `.jshintrc` that you wish to use.

![Check JSHint Plugin](images/EclipseIDE_JSHintPreferencesConfigFile.png)

# What is the difference with jshint-eclipse?

[jshint-eclipse](https://github.com/eclipsesource/jshint-eclipse) provides the capability to validate your JavaScript files with JSHint.  
Differences with the tern-jshint are : 

 * tern-jshint is able to validate JavaScript files when you are typing while jshint-eclipse cannot do that.
 * tern-jshint is executed with node.js while jshint-eclipse is executed with Rhino.
 * tern-jshint highlight the text where there is an error while tern-jshint adds just a warning icon.
 * tern-jshint support warning and error (but it cannot be customized today). 
 * TernBuilder must be improved.
 * jshint-eclipse has a powerfull support to match files which must be validated. Tern IDE must improve Tern Script path to ignore files for instance.
 * tern-jshint cannot be customized.