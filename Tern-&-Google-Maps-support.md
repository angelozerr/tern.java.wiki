[tern.googleapi](https://github.com/angelozerr/tern.googleapi) provides the [gmaps](https://github.com/angelozerr/tern.googleapi/tree/master/plugin) tern plugin which gives you a support for [Google Maps JavaScript API](https://developers.google.com/maps/documentation/JavaScript/).

After [installing](Installation-Update-Site) and [converting your project as Tern Project](https://github.com/angelozerr/tern.java/wiki/Tern-Eclipse-IDE#convert-to-tern-project), go at [Tern project property](Tern-Project-Properties), click on **Tern / Modules** item and select the **Google Maps** tern plugin and the version : 

![Select ExtJS Plugin](images/EclipseIDE_GMapsCheckPlugin.png)

After that you can benefit with Google Maps completion : 

![Google Maps Completion](images/EclipseIDE_GMapsCompletion.png)

Completion works for Google Maps method : 

![Google Maps Completion On Map](images/EclipseIDE_GMapsCompletionOnMap.png)

This Google Maps tern plugin can be used inside WebBrowser. You can see demo [here](http://codemirror-java.opensagres.eu.cloudbees.net/codemirror-JavaScript/demo/gmaps.html).

# Object literal 

Completion for object literal : 

![GMaps Object literal completion](images/EclipseIDE_GMapsObjectLiteralCompletion.png)
 
Validation for object literal (which is available if you enable the (Semantic) [Lint](https://github.com/angelozerr/tern.java/wiki/Tern-Linter-Lint) linter) : 

![GMaps Object literal validation](images/EclipseIDE_GMapsObjectLiteralValidation.png)

# Web Browser

You can play with [online demo](http://demo-angelozerr.rhcloud.com/CodeMirror-Java/gmaps.html) which uses CodeMirror (inside Web Browser).