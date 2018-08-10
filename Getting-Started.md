# Getting Started

This page explains how to install and configure **Tern IDE**. This Eclipse plugin is based on the powerful JavaScript inference engine [tern.js](http://ternjs.net/)
which is written in JavaScript. 

You can see [the online tern demo](http://ternjs.net/doc/demo.html) which uses tern in Web Browser with CodeMirror.

To use this engine on Java context, [tern.java](https://github.com/angelozerr/tern.java) is used. It executes
tern.js with [node.js](http://nodejs.org/). That's why you will see that, you must install [node.js](http://nodejs.org/) server or use an embedded [node.js](http://nodejs.org/). 

[tern.js](http://ternjs.net/) is able to manage any JavaScript framework by developping a tern plugin (see [Tern modules](#tern-modules) to know list of tern plugin). For instance, here a screenshot with a jQuery completion : 

![jQuery completion](images/EclipseIDE_jQueryCompletionOnOn.png)

If you want to use : 

 * **AngularJS** please install [AngularJS Eclipse](https://github.com/angelozerr/angularjs-eclipse) which is based on tern.java.
 * **Grunt/Gulp** please install [JavaScript Build Eclipse](https://github.com/angelozerr/jsbuild-eclipse) which is based on tern.java.

# Installation 

**Tern IDE** is developped/tested with Eclipse 4.5 (Mars). It is advised to use this Eclipse version (even if Tern IDE could work with older version of Eclipse).

To install **Tern IDE**, please read [Installation - Update Site](Installation-Update-Site) section.

When you will use Tern IDE update site you will see that:

![Update site](images/EclipseIDE_PluginInstallationWithUpdateSite.png)

You must select:

 * **Tern - Embed Node.js** if you have not [node.js](http://nodejs.org/) installed on your computer. Node.js is required to execute tern.js.
 * **Tern IDE** to use tern with Eclipse IDE.
 * **Tern - Tooling** if you want to generate tern plugin, JSON Type Definition or Web Browser editor (CodeMirror, Ace, Orion) with tern. For more information please read [Tern Toolings](Tern-Toolings)

# Tern Configuration

Now you must convert your project to Tern Project : 

![Convert To Tern Project](images/EclipseIDE_ConvertToTernProject.png)

# Preferences Settings

This section explains how to configure tern to use a JavaScript framework.

## Global Preferences

This section is about "global preferences" dialog that you open  with **Window/Preferences**.

### Node.js

Tern IDE is based on the JavaScript inference engine [tern.js](http://ternjs.net/) which is written in JavaScript. To use it, tern is executed with [node.js](http://nodejs.org/) (Rhino is too slow for that). You must configure [node.js](http://nodejs.org/). To do that you can :
 
 * use your installed [node.js](http://nodejs.org/). For that, you must select the "Native node" install type and select the well node file : 

![Native Node](images/EclipseIDE_TernNodejsConfigurationNativeNode.png)

when the  native node is selected, it searches node binary in default folders installation (ex : "C:\Program Files\nodejs\node.exe" for Windows) and if it doesn't find,
it searches in your node in your "PATH" environment.   

If you wish to [download and install node.js](http://nodejs.org/download/), it's important to restart your computer before using Tern IDE in order to your OS update correctly your "PATH" environment with your installed node.js.

 * use an embed node. For that you must install the well embed node.js according your OS : 

![Embed Node](images/EclipseIDE_TernNodejsConfigurationEmbedNode.png)

## Project preferences

This section is about "project properties" dialog which is available if you select your project and use "Properties" menu item of the contextual menu (or Alt/Enter).

### Tern Modules

Tern module is a [Tern Plugin](http://ternjs.net/doc/manual.html#plugins) or [JSON Type definition](http://ternjs.net/doc/manual.html#typedef).

Here a list of available tern modules : 

  - [AngularJS](https://github.com/angelozerr/angularjs-eclipse)
  - [AlloyUI](Tern-&-AlloyUI-support)
  - [Browser](Tern-&-Browser-support)
    - [Extension](Tern-&-Browser-Extension-support)
  - [Bootstrap](Tern-&-Bootstrap-support)    
  - [CKEditor](Tern-&-CKEditor-support)
  - [CordovaJS](Tern-&-CordovaJS-support)
  - [Dojo Toolkit](Tern-&-DojoToolkit-support)
  - [ECMAScript](Tern-&-ECMAScript-support)
    - [ES5](Tern-&-ECMAScript5-support)  
    - [ES6](Tern-&-ECMAScript6-support)  
  - [ExtJS](Tern-&-ExtJS-support)
  - **Game**
    - [Phaser](Tern-&-Phaser-support)  
  - **Google**
    - [Google Apps Script](Tern-&-Google-Apps-Script-support)
    - [Chrome Extension](Tern-&-Chrome-Extension-support)
    - [Closure Library](Tern-&-Closure-support)
    - [Google Charts](Tern-&-Google-Charts-support)    
    - [Google Maps](Tern-&-Google-Maps-support)
  - [jQuery](Tern-&-jQuery-support)
    - [Extension](Tern-&-jQuery-Extension-support)  
    - [jQuery UI](Tern-&-jQueryUI-support)
    - [jQuery Mobile](Tern-&-jQueryMobile-support)
  - [JSDoc Support](Tern-&-JSDoc-support)    
  - [Liferay](Tern-&-Liferay-support)
  - [Meteor](Tern-&-Meteor-support)
  - [Node.js](Tern-&-Node.js-support)
    - [Extension](Tern-&-Node-Extension-support) 
    - [Express](Tern-&-Node-Express-support)
    - [MongoDB Native](Tern-&-Node-MongoDB-Native-support)
    - [Mongoose](Tern-&-Node-Mongoose-support)
  - [Qooxdoo](Tern-&-Qooxdoo-support)
  - [snabbt.js](Tern-&-Snabbt-support)
  - [RequireJS](Tern-&-RequireJS-support)
    - [Extension](Tern-&-RequireJS-Extension-support)  
    - [Delite](Tern-&-Delite-support)
  - [Tabris.js](Tern-&-Tabris-support)
  - [three.js](Tern-&-Threejs-support)  
  - [Titanium](Tern-&-Titanium-support)
  - [YUI Library](Tern-&-YUI-Library-support)
  - **Completion**
    - [Completion Guess](Tern-&-Completion-Guess-support)
    - [Completion String](Tern-&-Completion-String-support)
  - **[Linter (Validator)](Tern-Linter)**
    - [Lint](Tern-Linter-Lint)
      - [JSDoc](Tern-&-JSDoc-support#validation)
    - [ESLint](Tern-Linter-ESLint)
    - [JSHint](Tern-Linter-JSHint)
    - [JSCS](Tern-Linter-JSCS)
  - **Tests**
    - [Chai](Tern-&-Chai-support)
    - [Jasmine](Tern-&-Jasmine-support)
    - [Protractor](Tern-&-Protractor-support)
    - [QUnit](Tern-&-QUnit-support)
  - **JavaScript Build**
    - [Grunt](https://github.com/angelozerr/jsbuild-eclipse/wiki/Getting-Started)
    - [Gulp](https://github.com/angelozerr/jsbuild-eclipse/wiki/Getting-Started)

You can select a tern module by clicking on the **Tern / Modules** item : 

![Tern Modules](images/EclipseIDE_DojoToolkitCheckPlugin.png)

### Scripts path

When tern is used for completion, validation, hover, hyperlink, it must load before (just the first time) a list of your JavaScript. To do that you must configure your script paths by selecting your js folder which contains your JavaScripts (it's the same thing than for Java build path) :

![Script paths](images/EclipseIDE_TernScriptPathsConfiguration.png)

For more information, please read [Tern Script Path](Tern-Script-Path)

# Validator

Tern IDE provides several linter like ESLint, JSHint. Please read [Tern Linter](https://github.com/angelozerr/tern.java/wiki/Tern-Linter) section for more information.

# Let's go!

At this step we have finished to configure Tern IDE Eclipse, now it's time to check that everything works (tern with node.js is well configured).

## JavaScript Editor

Open a JavaScript editor, fill it with :

	var arr = ["a", "b"];
	arr.

and try to open completion after dot of arr variable. It must show completion items for array :

![Array Completion](images/EclipseIDE_ArrayCompletion.png)

This feature is managed by tern, if it doesn't work, see [Troubleshooting](#wiki-troubleshooting) section.

# Troubleshooting

If you have checked your configuration and completion doesn't work for HTML and JavaScript editor, it means that there is a problem with tern with node.js. To verify that you can see errors with :

 * **Error log** view.
 * **Tern console**

## Error log view

![TernErrorLog](images/TernErrorLog.png)

## Tern console

You can trace the start of node.js server and the request/response of the tern server by using the Eclipse console.

To do that, you must active the tern console for your project:

![TernConsoleProjectProperties](images/TernConsoleProjectProperties.png)

If you retry to execute completion for instance to use tern server, you will see the node.js command and the error in the console:

![TernConsoleError](images/TernConsoleError.png)

When you will have not problem, you can see the JSON request/response of the tern server when it is use it:

![TernConsoleOK](images/TernConsoleOK.png)

See [Tern Console](Tern-Console) for more information.

If you have again, problem, please create an issue [here](https://github.com/angelozerr/tern.java/issues).