Here's a list of the most noteworthy things in the tern.java 1.0.0 release which will be available for download at ?. You can see [issues for 1.0.0](https://github.com/angelozerr/tern.java/milestones/1.0.0) 

# Include/Exclude Tern script paths

When the completion, hyperlink, hover, validation is executed the first time tern.java load some JavaScript files according your configuration of tern script paths. 

You can have performance problem, for instance if you use bower, npm which `download a lot of JavaScript files` inside `/bower_component` , `/node_modules` folder. Eclipse Mars excludes now by default those folders; tern.java is now able to use it.

To improve performance, now you can `include/exclude JavaScripts files` to load by using `JSDT JavaScript / Include Path` : 

![Include/Exclude path](images/EclipseIDE_TernSciptPathIncludeExcludeWithJSDT.png) 

If you go at `Tern /Scripts Path`, you can check that JavaScript files from your `/bower_component` , `/node_modules` folders will be ignored by tern.java: 

![Include/Exclude path check](images/EclipseIDE_TernSciptPathIncludeExcludeCheck.png)

# Node  (required module)

## Completion 

[Node support](Tern-&-NodeJS-support) was improved to support hover for required module : 

![Node Hover](images/EclipseIDE_NodeJSHoverOnRequire.png)

## Validation

Node extension

# RequireJS (required module)

[RequireJS support](Tern-&-RequireJS-support) was improved to support required module. 

## Completion 

![RequireJS Completion](images/EclipseIDE_RequireJSCompletionOnRequiredModule.png)

## Hyperlink

![RequireJS Hyperlink](images/EclipseIDE_RequireJSHyperlinkOnRequiredModule.png)

## Hover

?

## Validation

RequireJS Extension

# Tern Hyperlink inside HTML

Tern hyperlink is now available inside HTML editor : 

![HTML tern hyperlink](images/EclipseIDE_HTMLTernHyperlink.png)

# Browser Extension

[Browser Extension](Tern-&-Browser-Extension-support) provides advanced features like completion, hyperlink, validation 

 * for HTML elements ids : 

![Browser Extension Completion](images/EclipseIDE_BrowserExtensionElementIdCompletion.png)

* for CSS Selectors : 

![Browser Extension Completion](images/EclipseIDE_BrowserExtensionCSSSelectorsCompletion.png)

## jQuery Extension

[jQuery Extension](Tern-&-jQuery-Extension-support) gives the capability to provide support for CSS selectors : 

![jQuery Extension Completion](images/EclipseIDE_jQueryExtensionCSSSelectorsCompletion.png)

## YUI

![YUI Completion](images/EclipseIDE_YUICSSSelectorsCompletion.png)

# Delite

Add a support for [Delite](http://ibm-js.github.io/delite/) :

![jQuery Mobile Completion](images/EclipseIDE_DeliteCompletion.png)

For more information, please read [Delite](Tern-&-Delite-support). 

# Validation 

[Lint](Tern-Linter-Lint) validator was improved.

## Multiple type support

The [Lint](Tern-Linter-Lint) validator is able to validate multiple types: 

![Validation with multiple type](images/EclipseIDE_JSDocValidationCannotConvert.png)

## JSDoc support

The [Lint](Tern-Linter-Lint) validator is able to validate your JavaScript files by using JSDoc annotations : 

 * here a sample with assignment type error :   

![Validation with JSDoc](images/EclipseIDE_JSDocValidationTypeMismatch.png) 

 * here a sample with function parameter type error:

![Validation with JSDoc](images/EclipseIDE_JSDocValidationInvalidArgument.png)

