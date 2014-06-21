# Getting Started

This page explains how to install and configure **Tern IDE**. This Eclipse plugin is based on the powerful javascript inference engine [tern.js](http://ternjs.net/)
which is written in javascript. To use this engine on Java context, [tern.java](https://github.com/angelozerr/tern.java) is used. It executes
tern.js with [node.js](http://nodejs.org/). That's why you will see that, you must install [node.js](http://nodejs.org/) server or use an embed [node.js](http://nodejs.org/). 

If you want to have AngularJS, please install [AngularJS Eclipse](https://github.com/angelozerr/angularjs-eclipse) which is based on tern.java.

# Installation 

**Tern IDE** is developped/tested with Eclipse Kepler. It is adwised to use Kepler (even if Tern IDE could work with older version of Eclipse).

To install **Tern IDE**, please read [Installation - Update Site](Installation-Update-Site) section.

When you will use Tern IDE update site you will see that:

![Update site](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_PluginInstallationWithUpdateSite.png)

You must select:

 * the well *Embed Node.js* according your OS, only if you have not [node.js](http://nodejs.org/) installed on your computer.
 * **Tern IDE** to use tern with Eclipse IDE.
 * **Tern - Tooling** if you want to generate tern plugin, JSON Type Definition or Web Browser editor (CodeMirror, Ace, Orion) with tern. For more information please read [Tern Toolings](Tern-Toolings)

# Tern Configuration

Now you must convert your project to Tern Project : 

![Convert To Tern Project](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_ConvertToTernProject.png)

# Preferences Settings

This section explains how to configure tern and angular.

## Global Preferences

This section is about "global preferences" dialog that you open  with **Window/Preferences**.

### Node.js

Tern IDE is based on the javascript inference engine [tern.js](http://ternjs.net/) which is written in Javascript. To use it, tern is executed with [node.js](http://nodejs.org/) (Rhino is too slow for that). You must configure [node.js](http://nodejs.org/). To do that you can :
 
 * use your installed [node.js](http://nodejs.org/). For that, you must select the "Native node" install type and select the well node file : 

![Native Node](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_TernNodejsConfigurationNativeNode.png)

when the  native node is selected, it searches node binary in default folders installation (ex : "C:\Program Files\nodejs\node.exe" for Windows) and if it doesn't find,
it searches in your node in your "PATH" environment.   

If you wish to [download and install node.js](http://nodejs.org/download/), it's important to restart your computer before using Tern IDE in order to your OS update correctly your "PATH" environment with your installed node.js.

 * use an embed node. For that you must install the well embed node.js according your OS : 

![Embed Node](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_TernNodejsConfigurationEmbedNode.png)