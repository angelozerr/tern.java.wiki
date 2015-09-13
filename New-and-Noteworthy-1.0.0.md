Here's a list of the most noteworthy things in the tern.java 1.0.0 release which is available for download since 30/08/2015. You can see [issues for 1.0.0](https://github.com/angelozerr/tern.java/milestones/1.0.0) 

# Include/Exclude Tern script paths

When the completion, hyperlink, hover, validation is executed the first time tern.java load some JavaScript files according your configuration of tern script paths. 

You can have performance problem, for instance if you use bower, npm which `download a lot of JavaScript files` inside `/bower_component` , `/node_modules` folder. Eclipse Mars excludes now by default those folders; tern.java is now able to use it.

To improve performance, now you can `include/exclude JavaScripts files` to load by using `JSDT JavaScript / Include Path` : 

![Include/Exclude path](images/EclipseIDE_TernSciptPathIncludeExcludeWithJSDT.png) 

If you go at `Tern /Scripts Path`, you can check that JavaScript files from your `/bower_component` , `/node_modules` folders will be ignored by tern.java: 

# ECMAScript 6 (Promise)

ES6 [Promise](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/Promise) was improved. You can benefit with `Promise#then` value completion : 

![Promise Then](images/EclipseIDE_ECMAScript6PromiseThenCompletion.png)

See [promise.js tests](https://github.com/marijnh/tern/blob/master/test/cases/promise.js) to know the other Promise features that tern can support.

# Node  (required module)

## Node - Hover

[Node support](Tern-&-NodeJS-support) was improved to support hover for required module : 

![Node Hover](images/EclipseIDE_NodeJSHoverOnRequire.png)

## Node - Validation

Node extension

# RequireJS (required module)

[RequireJS support](Tern-&-RequireJS-support) was improved to support required module. 

## RequireJS - Completion 

![RequireJS Completion](images/EclipseIDE_RequireJSCompletionOnRequiredModule.png)

## RequireJS - Hyperlink

![RequireJS Hyperlink](images/EclipseIDE_RequireJSHyperlinkOnRequiredModule.png)

## RequireJS - Validation

[RequireJS Extension](Tern-&-RequireJS-Extension-support) provides the capability to validate required module : 

![RequireJS Validation](images/EclipseIDE_RequireJSValidationOnRequiredModule.png)

# Delite

Add a support for [Delite](http://ibm-js.github.io/delite/) :

![Delite Completion](images/EclipseIDE_DeliteCompletion.png)

As Delite uses RequireJS, you can benefit with the whole features of [RequireJS support](Tern-&-RequireJS-support).

For more information, please read [Delite](Tern-&-Delite-support). 

# Tern Hyperlink inside HTML

Tern hyperlink is now available inside HTML editor : 

![HTML tern hyperlink](images/EclipseIDE_HTMLTernHyperlink.png)

# Browser Extension

[Browser Extension](Tern-&-Browser-Extension-support) provides advanced features like completion, hyperlink, validation 

 * for HTML elements ids : 

![Browser Extension Completion](images/EclipseIDE_BrowserExtensionElementIdCompletion.png)

* for CSS Selectors : 

![Browser Extension Completion](images/EclipseIDE_BrowserExtensionCSSSelectorsCompletion.png)

# jQuery Extension

[jQuery Extension](Tern-&-jQuery-Extension-support) gives the capability to provide support for CSS selectors : 

![jQuery Extension Completion](images/EclipseIDE_jQueryExtensionCSSSelectorsCompletion.png)

# YUI improvement

![YUI Completion](images/EclipseIDE_YUICSSSelectorsCompletion.png)

# YUI - Validation

[Lint](Tern-Linter-Lint) validator was improved.

# tern-lint improvement

## Multiple type support

The [Lint](Tern-Linter-Lint) validator is able to validate multiple types: 

![Validation with multiple type](images/EclipseIDE_JSDocValidationCannotConvert.png)

## JSDoc support

The [Lint](Tern-Linter-Lint) validator is able to validate your JavaScript files by using JSDoc annotations : 

 * here a sample with assignment type error :   

![Validation with JSDoc](images/EclipseIDE_JSDocValidationTypeMismatch.png) 

 * here a sample with function parameter type error:

![Validation with JSDoc](images/EclipseIDE_JSDocValidationInvalidArgument.png)

# Validation Settings Changed

When you add/remove a [linter](Tern-Linter) ([Lint](Tern-Linter-Lint), [JSHint](Tern-Linter-JSHint), etc) : 

 * at hand from your `.tern-project`
 * or with the UI `Tern -> Modules` property page:

![Add Lint](images/EclipseIDE_ValidationSettingsChangedAddLint.png)

a dialog appears to launch or not the validation.

![Dialog](images/EclipseIDE_ValidationSettingsChangedDialog.png)

The click on **Yes** button execute the validation : 

![Marker](images/EclipseIDE_ValidationSettingsChangedMarkerError.png)

# Tern Explorer

[Tern Explorer](Tern-Outline-support) is an Eclipse View which looks like **JSDT Outline** and try to improve it:

![Tern Explorer](images/EclipseIDE_TernExplorer.png)