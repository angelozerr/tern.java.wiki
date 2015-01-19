Here's a list of the most noteworthy things in the tern.java 0.8.0 release which will be available for download at ?. You can see [issues for 0.8.0](https://github.com/angelozerr/tern.java/issues?milestone=6&page=1&state=closed)

# Tern completion

# Tern modules

## Guess types

When completion is applied, it's possible to open a second completion with variable which matches the type of the parameter function.

To activate this mode, you must check the Guess Completion tern plugin : 

![tern completion](images/EclipseIDE_GuessTypesCheckPlugin.png)

After that, when you open a completion : 

![tern completion](images/EclipseIDE_GuessTypesTernCompletion.png)

and you apply a completion item (here `addEventListener`), guess type opens a second popup with variables. In this case `string` variables are shown, 
because the first parameter of `addEventListener` is `string` type : 
 
![Completion applied](images/EclipseIDE_GuessTypesCompletionApplied.png)

See [Completion Guess](Tern-&-Completion-Guess-support) for more informations.

## node.js & module completion

tern.js is able to implement your own completion. The node.js tern plugin uses this feature to support completion for module : 

![node.js completion module](images/EclipseIDE_NodeJSCompletionOnRequireModule.png)

## node.js & require module validation

If you select Node lint, you can benefit with validation for require module : 

![node lint](images/EclipseIDE_NodeJSLintOnRequireModule.png)

## RequireJS object literal completion

Tern is now able to support object literal completion. This feature is used for RequireJS config object : 

![Completion for RequireJS](images/EclipseIDE_RequireJSCompletionOnRequireJSConfig.png)

When you apply completion, it generates a property key/value :

![Completion for RequireJS](images/EclipseIDE_RequireJSCompletionOnRequireJSConfigApply.png)

## Jasmine support

Add [Jasmine](http://jasmine.github.io/) support: 

![Jasmine describe Completion Apply](images/EclipseIDE_JasmineExpectCompletion.png)

For more information, please read [Jasmine support](Tern-&-Jasmine-support)

## Protractor support

Add [Protractor](http://angular.github.io/protractor/#/) support: 
 
![Protractor By Completion](images/EclipseIDE_ProtractorByCompletion.png)

For more information, please read [Protractor support](Tern-&-Protractor-support)

## snabbt.js support

Add [snabbt.js](http://daniel-lundin.github.io/snabbt.js/) support: 
 
![snabbt Completion](images/EclipseIDE_SnabbtObjectLiteralCompletion.png)

For more information, please read [snabbt.js support](Tern-&-Snabbt-support)

# Tern Toolings

Download tern plugins from ternjs plugins.json 

![](https://cloud.githubusercontent.com/assets/1932211/5320373/8ae650fc-7cb1-11e4-978f-edee13a0105a.png)