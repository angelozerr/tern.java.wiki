Here's a list of the most noteworthy things in the tern.java 0.8.0 release which will be available for download at ?. You can see [issues for 0.8.0](https://github.com/angelozerr/tern.java/issues?milestone=6&page=1&state=closed)

# Tern completion

## Completion Guess

When completion is applied, it's possible to open a second completion with variable which matches the type of the parameter function : 
![Completion applied](images/EclipseIDE_GuessTypesCompletionApplied.png)

See [Completion Guess](Tern-&-Completion-Guess-support) for more informations.

## Completion String

![Completion String](images/EclipseIDE_CompletionString.png)

See [Completion String](Tern-&-Completion-String-support) for more informations.

# Tern modules

## ECMAScript 6 support

Add [ECMAScript 6](https://developer.mozilla.org/en-US/docs/Web/JavaScript/New_in_JavaScript/ECMAScript_6_support_in_Mozilla) support: 

![ECMAScript6 Promise Completion](images/EclipseIDE_ECMAScript6PromiseCompletion.png)

For more information, please read [ECMAScript6 support](Tern-&-ECMAScript-support#ecmascript-6)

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

# Preferences

## Default modules

When you convert a project to tern, `ECMAScript 5` and `Completion guess` is available by default. To change that you can change the global preferences !   

![Default modules](images/EclipseIDE_DefaultModulesPreferences.png)

# Tern Toolings

Download tern plugins from ternjs plugins.json 

![](https://cloud.githubusercontent.com/assets/1932211/5320373/8ae650fc-7cb1-11e4-978f-edee13a0105a.png)