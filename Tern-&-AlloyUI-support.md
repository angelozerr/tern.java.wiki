# Why AlloyUI Tern plugin?

[AlloyUI](http://alloyui.com/) is a framework built on top of YUI3 (JavaScript) that uses Bootstrap (HTML/CSS) to provide a simple API for building high scalable applications.

[Liferay](https://www.liferay.com) uses [AlloyUI](http://alloyui.com/), so a Tern Plugin for AlloyUI is interesting to provide **AlloyUI completion in Javascript editor** in several context  :

 * **Eclipse IDE**: Liferay IDE could integrate Tern IDE to benefit from AlloyUI completion in JSDT Javascritpt Editor.
 * ** Web Browser**: WebContent can include some Javascript like AlloyUI. With the tern plugin, completion could be available for AUI. It exists today a CodeMirror Addon to plug it to tern, but AUI uses ACE Editor, but I think it will be easy to create it.

PAY ATTENTION : the [alloyui.js](https://github.com/angelozerr/tern.java/blob/master/core/tern.server.nodejs/node_modules/tern/plugin/alloyui.js) tern plugin is just a simple POC.
It manages just few methods of AUI functions like A.Node.one, A.Node.addClass, but not the whole. I think it should be very cool to generate Tern JSON Def from the AUI documentation. 
For that, any help are welcome!

# AlloyUI & Web Browser

You can see online demo at http://codemirror-java.opensagres.eu.cloudbees.net/codemirror-javascript/demo/alloyui.html

# AlloyUI & Eclipse IDE 

After installing and converting your project as Tern Project (see [Tern-Eclipse-IDE](https://github.com/angelozerr/tern.java/wiki/Tern-Eclipse-IDE)), you can check the AlloyUI plugin:

![Check AlloyUI Plugin](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_AlloyUICheckPlugin.png)

After that you can benefit with AlloyUI completion on AUI :

![Completion on AUI](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_AlloyUICompletionOnAUI.png)

Completion on AUI functions are available like use function : 

![Completion on AUI.use](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_AlloyUICompletionOnAUIUse.png)

The A variable coming from the function callback is recognized as YUI instance, 

![Completion on fnA](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_AlloyUICompletionOnFnA.png)

If you use 'aui-node', you will see that YUI instance is injected in the callback function with **one** method coming from the 'aui-node' module : 

![Completion on 'aui-node' module](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_AlloyUICompletionOnAUINodeModule.png)

A.one returns an instance of (YUI)Node, you can benefit with completion of (YUI)Node :

![Completion on AUI](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_AlloyUICompletionOnYUINode.png)