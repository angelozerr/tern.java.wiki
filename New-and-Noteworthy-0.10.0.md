Here's a list of the most noteworthy things in the tern.java 0.10.0 release which is available for download since 18/06/2015. You can see [issues for 0.10.0](https://github.com/angelozerr/tern.java/milestones/0.10.0) 

# Icon for completion & hover

Completion & hover icon is generated at runtime by merging the origin module (YUI, Node, etc) and the JavaScript type (Sting, Number, Boolean, Array, Function) : 

![YUI submodules completion](images/0.10.0/EclipseIDE_ModuleAndJSTypeIcon.png)

# Multi types support

ternjs is now available to support multiple types. For instance `String#replace` have a `pattern` parameter which can have 2 types :  

 * `string`  
 * or  `RegExp`

## Hover

The hover displays the multiple types : 

![Tern hover multi types](images/0.10.0/EclipseIDE_TernHoverMultiTypes.png)

## Guess parameter types

tern-guess-types was improved to support multiple type. If you open tern completion for `string` and select `replace` : 

![Tern completion multi types](images/0.10.0/EclipseIDE_TernCompletionMultiTypes.png)

When you apply completion, tern guess types gives the capability to retrieve variables, functions for each function parameters. Here a screenshot which shows a list of variable with string type for the `pattern` type argument : 

![Tern guess types multi types](images/0.10.0/EclipseIDE_TernGuessTypesMultiTypes.png)

# JSDoc Support options

[JSDoc Support](Tern-&-JSDoc-support#strong-option) can be configured with 2 options :

 * [strong](Tern-&-JSDoc-support#strong-option) : `can be set to true to assign a higher-than-default weight to the types it finds in comments, and thus overrides inferred types`.
 * [fulldocs](Tern-&-JSDoc-support#fulldocs-option) : `can be set to true to return the full comment text instead of the first sentence.`

# YUI & AlloyUI improvement

## YUI & AlloyUI modules

YUI and AlloyUI tern plugins supports now completion and validation for both **modules** (eg : `aui-tree`) and **submodules** (eg : `aui-tree-data`) : 

![YUI submodules completion](images/EclipseIDE_YUICompletionForYUseSubModules.png)

## YUI Class extension & mix

[Anim](http://yuilibrary.com/yui/docs/api/classes/Anim.html) class extends [Base](http://yuilibrary.com/yui/docs/api/classes/Base.html) which provides none methods/properties but which **[uses](http://yui.github.io/yuidoc/syntax/#uses)** several classes like [BaseCore](http://yuilibrary.com/yui/docs/api/classes/BaseCore.html), [AttributeCore](http://yuilibrary.com/yui/docs/api/classes/AttributeCore.html). The tern plugin is able to mix 
BaseCore, AttributeCore methods/properties in Base to provide for instance [addAttr](http://yuilibrary.com/yui/docs/api/classes/AttributeCore.html#method_addAttr):

![AlloyUI Anim & Mix](images/EclipseIDE_AlloyUIAnimClassWithMix.png)

## A.Node Augments

AlloyUI [A.Node](http://alloyui.com/api/classes/A.Node.html) augments the [YUI3 Node](http://alloyui.com/api/classes/Node.html) with more util methods. The tern plugin is able to mix YUI3 node with AlloyUI A.Node to provide for instance [ancestorsByClassName](http://alloyui.com/api/classes/A.Node.html#method_ancestorsByClassName):

![AlloyUI augments node](images/EclipseIDE_AlloyUIAugmentsNode.png)

# Dojo 1.10

Dojo 1.10 support is now available. Completion on AMD module is available : 

![Dojo AMD module](images/EclipseIDE_DojoToolkitCompletionOnAMDModule.png)

# jQuery UI

Add a support for [jQuery UI](http://jqueryui.com/) :

![jQuery UI Completion](images/EclipseIDE_jQueryUICompletion.png)

For more information, please read [jQuery UI](Tern-&-jQueryUI-support).

# jQuery Mobile

Add a support for [jQuery Mobile](http://jquerymobile.com/) :

![jQuery Mobile Completion](images/EclipseIDE_jQueryMobileCompletion.png)

For more information, please read [jQuery Mobile](Tern-&-jQueryMobile-support).

# QUnit

Add a support for [QUnit](http://qunitjs.com/) :

![QUnit Completion](images/EclipseIDE_QUnitCompletionAssert.png)

For more information, please read [QUnit](Tern-&-QUnit-support).

# Bootstrap

Add a support for [Bootstrap](http://getbootstrap.com/) :

![Bootstrap Completion](images/EclipseIDE_BootstrapCompletion.png)

For more information, please read [Bootstrap](Tern-&-Bootstrap-support).

# Google Charts

Add a support for [Google Charts](https://developers.google.com/chart/interactive/docs/reference) :

![three.js Completion](images/EclipseIDE_GChartsCompletion.png)

For more information, please read [Google Charts](Tern-&-GCharts-support).

# three.js

Add a support for [three.js](http://threejs.org/) :

![three.js Completion](images/EclipseIDE_ThreejsCompletion.png)

For more information, please read [three.js](Tern-&-Threejs-support).

# Chrome Extension API

Add a support for [Chrome Extension API](https://developer.chrome.com/extensions/api_index) :

![Chrome Extension API Completion](images/EclipseIDE_ChromeExtensionCompletion.png)

For more information, please read [Chrome Extension API](Tern-&-Chrome-Extension-support).

# Appcelerator Titanium 

Add a basic support for [Appcelerator Titanium](http://docs.appcelerator.com/titanium/3.0/) :

![Titanium Completion](images/EclipseIDE_TitaniumCompletion.png)

For more information, please read [Titanium](Tern-&-Titanium-support).

# Completion guess

Your project uses somes tern modules. For instance if you use browser support and you execute the completion like this : 

![Completion guess true](images/EclipseIDE_CompletionGuessWithTrue.png)

You can see methods of `getElement` of DOM node in the completion although the `a` variable is not a DOM node, why? It's because default [guess of completion](http://ternjs.net/doc/manual.html#req_completions) :

```
When completing a property and no completions are found, 
Tern will use some heuristics to try and return some properties anyway. 
Set this to false to turn that off.
```

Now you can change the guess value with `Tern / Completion` project properties : 

![Completion guess true](images/EclipseIDE_CompletionGuessPreferences.png)

If you execute completion, you will see none result : 

![Completion guess false](images/EclipseIDE_CompletionGuessWithFalse.png)