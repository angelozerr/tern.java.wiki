[tern-closure](https://github.com/google/tern-closure) provides the [closure](https://github.com/google/tern-closure/blob/master/closure.js) tern plugin which adds a support for [Closure Compiler annotations](https://developers.google.com/closure/compiler/docs/js-for-compiler) and the [Closure Library](https://developers.google.com/closure/library/)

This support provides completion, hyperlink, text hover and validation for Closure framework. here a screenshot with Closure completion : 

![Completion on DOM](images/EclipseIDE_ClosureCompletionOnDOm.png)

# Closure configuration

After [installing](Installation-Update-Site) and [converting your project as Tern Project](https://github.com/angelozerr/tern.java/wiki/Tern-Eclipse-IDE#convert-to-tern-project), go at [Tern project property](Tern-Project-Properties), click on **Tern / Modules** item and select the **closure** tern plugin : 

![Select Closure Plugin](images/EclipseIDE_ClosureCheckPlugin.png)

After that you can benefit with goog provide/request completion : 

![Goog Completion](images/EclipseIDE_ClosureCompletionOnGoog.png)

## Closure sources configuration

If you need more completion like goog.dom, etc, you need to copy [sources of Closure](https://github.com/google/closure-library/) in your Eclipse project :

![Closure source](images/EclipseIDE_ClosureCopySource.png)

You must configure this dirs as closure source : 

![Closure source](images/EclipseIDE_ClosureConfigureGrepDirs.png)

After this configuration, tern-closure uses the Closure sources to provide completion for classes :

![Completion on DOM](images/EclipseIDE_ClosureCompletionOnDOm.png)

# Features

## Closure completions

![Completion on DOM](images/EclipseIDE_ClosureCompletionOnDOm.png)

## Closure text hover

![Completion on DOM](images/EclipseIDE_ClosureTextHover.png)

## Closure hyperlink

![Closure Hyperlink](images/EclipseIDE_ClosureHyperlink.png)

## Closure Validation

If you select [lint](https://github.com/angelozerr/tern.java/wiki/Tern-&-Lint-Validation) tern module, you will benefit with validation : 

![Closure validation](images/EclipseIDE_ClosureValidation.png)