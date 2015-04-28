# Completion for AUI Framework.

[AlloyUI](http://alloyui.com/) is a framework built on top of YUI3 (JavaScript) that uses Bootstrap (HTML/CSS) to provide a simple API for building high scalable applications.

[Liferay](https://www.liferay.com) uses [AlloyUI](http://alloyui.com/), so a Tern Plugin for AlloyUI is interesting to provide **AlloyUI completion in JavaScript editor** like this : 

![Completion on AUI](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_AlloyUICompletionOnYUINode.png)

With Liferay, AlloyUI completion should be available in 2 contexts:

 * **Eclipse IDE**: when you write JSP inside Eclipse IDE, you can use scripts with AUI. I think it should be cool to have completion on AUI framework.
 * **Web Browser**: in the Liferay portal, you can edit WebContent, Template with a ACE EDitor and insert some scripts like AUI. I think it should be cool to have completion on AUI framework.
 
# AlloyUI Tern plugin 
 
[tern.js](http://ternjs.net/) is a JavaScript inference engine which can be used in Browser context and with tern.java, this engine can be used in Java context and Eclipse IDE context.
With tern, you can write your Tern plugin to manage your JavaScript framework. the [aui.js](https://github.com/angelozerr/tern.java/blob/master/core/tern.server.nodejs/node_modules/tern/plugin/aui.js) 
is a tern plugin which manages AUI. 

This tern plugin comes from [tern.yuidoc](https://github.com/angelozerr/tern.yuidoc/) project.

# AlloyUI & Web Browser

tern.js can be used inside a WebBrowser. It exists a CodeMirror Addon which is enable to plug tern with CodeMirror. 

If you wish to see in action AUI & CodeMirror, you can play with the online demo at http://codemirror-java.opensagres.eu.cloudbees.net/codemirror-JavaScript/demo/aui.html

Here a screenshot of AUI completion with CodeMirror : 

![Completion with CodeMirror](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_AlloyUICompletionWithCodeMirror.png)

In Liferay context, ACE Editor is used. I think it's not very difficult to develop the same glue than tern CodeMirror addon, to use Tern in ACE.

# AlloyUI & Eclipse IDE 

After installing and converting your project as Tern Project (see [Tern-Eclipse-IDE](https://github.com/angelozerr/tern.java/wiki/Tern-Eclipse-IDE)), you can check the AlloyUI plugin (check aui.js) :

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

# Completion for object literal : 

![YUI completion object literal](images/EclipseIDE_YUICompletionForY_AceEditorAttributes.png)
 
# Completion for available modules

 * Completion for modules : 

![YUI Completion module](images/EclipseIDE_YUICompletionForYUseModules.png)

 * Completion for submodules :
 
![YUI submodules completion](images/EclipseIDE_YUICompletionForYUseSubModules.png)

# Validation module & submodules
 
Validation module is available if you enable the (Semantic) [Lint](https://github.com/angelozerr/tern.java/wiki/Tern-Linter-Lint) linter) : 

![YUI validation module](images/EclipseIDE_YUIValidationForYUseModules.png)

# YUI Class extension & mix

[Anim](http://yuilibrary.com/yui/docs/api/classes/Anim.html) class extends [Base](http://yuilibrary.com/yui/docs/api/classes/Base.html) which provides none methods/properties but which **uses** several classes like [BaseCore](http://yuilibrary.com/yui/docs/api/classes/BaseCore.html), [AttributeCore](http://yuilibrary.com/yui/docs/api/classes/AttributeCore.html). The tern plugin is able to mix 
BaseCore, AttributeCore methods/properties in Base to provide for instance [addAttr](http://yuilibrary.com/yui/docs/api/classes/AttributeCore.html#method_addAttr):

![AlloyUI Anim & Mix](images/EclipseIDE_AlloyUIAnimClassWithMix.png)

# A.Node Augments

AlloyUI [A.Node](http://alloyui.com/api/classes/A.Node.html) augments the [YUI3 Node](http://alloyui.com/api/classes/Node.html) with more util methods. The tern plugin is able to mix YUI3 node with AlloyUI A.Node to provide for instance [ancestorsByClassName](http://alloyui.com/api/classes/A.Node.html#method_ancestorsByClassName):

![AlloyUI augments node](images/EclipseIDE_AlloyUIAugmentsNode.png)