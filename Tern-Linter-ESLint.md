# Tern Validation with ESLint

[tern-eslint](https://github.com/angelozerr/tern-eslint) provides the [eslint.js](https://github.com/angelozerr/tern-eslint/blob/master/eslint.js) Tern plugin which is enable to validate your JavaScript files with ESLint.

After [installing](Installation-Update-Site) and [converting your project as Tern Project](Tern-Eclipse-IDE#convert-to-tern-project), go at [Tern project property](Tern-Eclipse-IDE#tern-project-properties), you can check the **eslint** plugin. 

![Check ESLint Plugin](images/EclipseIDE_ESLintCheckPlugin.png)

or go at `Tern / Validation / ESLint` and click on `Enable` checkbox.

After that you your JavaScript files are validated with ESLint : 

![ESLint sample](images/EclipseIDE_ESLintSample.png)

# ESLint Preferences : 

You can configure ESLint with UI project property page `Tern / Validation / ESLint`. 

There are 2 means to configure ESLint : 

 * **config** : it stores the ESLint configuration in the `.tern-project`.
 * **configFile** : it uses a ESLint config from a selected `eslint.json` file.

## config

After checked the `Enable` checkbox, a treeview displays ESLint option that you can update : 

	TODO!

The ESLint configuration is saved inside `.tern-project` :

```json
{
	"plugins":{
		"eslint":{
			"config":{
				"rules": {
		    		"indent": 2
		  		}
			}
		}
	}
}
```

## configFile

If you prefer using a `eslint.json` file (which must be stored in your project), check the `Use config files` checkbox and click on `Browse` button to select the `eslint.json` that you wish to use.

![ESLint config file](images/EclipseIDE_ESLintPreferencesConfigFile.png)

The ESLint file to use is saved inside `.tern-project` :

```json
{
	"plugins":{
		"ESLint":{
			"configFile": "eslint.json"
		}
	}
}
```

# ESLint Quick Fix

ESLint provides [rules that support fixes]( http://eslint.org/docs/rules/). tern.java can use those fixes for `Quick Fix`:

![ESLint Quick Fix](images/EclipseIDE_ESLintQuickFix.gif)

# TODO : 

Provide an UI Preferences to customize ESLint. See https://github.com/angelozerr/tern.java/issues/234