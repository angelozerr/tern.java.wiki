# Tern Validation with JSHint

[tern-jshint](https://github.com/angelozerr/tern-jshint) provides the [jshint.js](https://github.com/angelozerr/tern-jshint/blob/master/jshint.js) Tern plugin which is enable to validate your JavaScript files with JSHint.

After [installing](Installation-Update-Site) and [converting your project as Tern Project](Tern-Eclipse-IDE#convert-to-tern-project), go at [Tern project property](Tern-Eclipse-IDE#tern-project-properties), you can check the `JSHint` plugin. 

![Check JSHint Plugin](images/EclipseIDE_JSHintCheckPlugin.png)

or go at `Tern / Validation / JSHint` and click on `Enable` checkbox.

After that your JavaScript files are validated with JSHint : 

![JSHint sample](images/EclipseIDE_JSHintSample.png)

# JSHint Preferences : 

You can configure JSHint with UI project property page `Tern / Validation / JSHint`. 

There are 2 means to configure JSHint : 

 * **config** : it stores the JSHint configuration in the `.tern-project`.
 * **configFile** : it uses a JSHint config from a selected `.jshintrc` file.

## config

After checked the `Enable` checkbox, a treeview displays JSHint option that you can update : 

![JSHint config](images/EclipseIDE_JSHintPreferencesConfig.png)

The JSHint configuration is saved inside `.tern-project` :

```json
{
	"plugins":{
		"jshint":{
			"config":{
				"curly":true,
				"maxerr":50
			}
		}
	}
}
```

## configFile

If you prefer using a `.jshintrc` file (which must be stored in your project), check the `Use config files` checkbox and click on `Browse` button to select the `.jshintrc` that you wish to use.

![JSHint config file](images/EclipseIDE_JSHintPreferencesConfigFile.png)

The JSHint file to use is saved inside `.tern-project` :

```json
{
	"plugins":{
		"jshint":{
			"configFile": ".jshintrc"
		}
	}
}
```

# What is the difference with jshint-eclipse?

[jshint-eclipse](https://github.com/eclipsesource/jshint-eclipse) provides the capability to validate your JavaScript files with JSHint.  
Differences with the tern-jshint are : 

 * tern-jshint is able to validate JavaScript files with a WTP Tern Validator : so it provides as you type validation (not supported by jshint-eclipse) and Manula/Build validation.
 * tern-jshint is executed with node.js while jshint-eclipse is executed with Rhino. Performance with tern-jshint should be better than jshint-eclipse.
 * tern-jshint highlight the text where there is an error while tern-jshint adds just a warning icon. 
 * jshint-eclipse has a powerfull support to match files which must be validated. Tern IDE uses JSDT Install Path where user can set complex pattern like minimatch.