Today [tern.java](https://github.com/angelozerr/tern.java) provides the [cordovajs](https://github.com/angelozerr/tern.java/blob/master/core/tern.core/node_modules/tern/plugin/cordovajs.js) Tern plug-in which gives a support for [Cordova.js](http://cordova.apache.org/). (we hope that the official [tern.js](http://ternjs.net/) whill host this plugin).

After installing and converting your project as Tern Project (see [Tern-Eclipse-IDE](https://github.com/angelozerr/tern.java/wiki/Tern-Eclipse-IDE)), open Project Properties, click on **Tern / Modules** item and select the **cordovajs** tern plugin : 

![Check CordovaJS Plugin](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_CordovaJSCheckCordovaJSPlugin.png)

After that you can benefit with cordova.js completion for cordova object as well as on other variables and methods provided by CordovaJS: 

![Completion For Cordova Object ](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_CordovaJSCompletionForCordovaObject.png)

Tern is able to provide the the content assist on cordova object's members: 

![Completion on Cordova Object](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_CordovaJSCompletionForCordovaObjectMembers.png)

# CordovaJS & Web Browser

tern.js can be used inside a WebBrowser. It exists a CodeMirror Addon which is enable to plug tern with CodeMirror. 

If you wish to see in action CordovaJS & CodeMirror, you can play with the online demo at http://codemirror-java.opensagres.eu.cloudbees.net/codemirror-JavaScript/demo/cordovajs.html

Here a screenshot of CordovaJS completion with CodeMirror : 

![Completion with CodeMirror](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_CordovaJSCompletionWithCodeMirror.png)