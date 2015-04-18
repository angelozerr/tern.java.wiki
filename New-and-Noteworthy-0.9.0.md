Here's a list of the most noteworthy things in the tern.java 0.9.0 release which is available for download since 04/16/2015. You can see [issues for 0.9.0](https://github.com/angelozerr/tern.java/issues?milestone=7&page=1&state=closed)

# Async tern completion

When your project have a lot of JavaScript files, it can take a long time for Tern to parse and analyse all of them. To avoid freeze of the UI when you try to open completion proposals, parsing and analysis of your JavaScript files is now done asynchronously with a Job. Additionally, all files from the script path are being uploaded to the server when you first open the file, so that you need to wait even less for the first completion proposals to appear.

When Tern server is parsing and analysing JavaScript files for a long time, completion proposals list shows now a message tell that Tern server is still working :

 * here a screenshot when completion calculation takes time: 
 
![Completion calculation](images/EclipseIDE_TernSynchFileCompletionToLongToCalculate.png)

* here a screenshot when Tern server is processing: 

![Completion server processing](images/EclipseIDE_TernSynchFileCompletionServerProcessing.png)
 
# WTP Tern Validator

You can validate your JavaScript files with JSHint, ESLint, JSCS or Lint based on WTP Tern Validator.

![JSHint validation](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_JSHintSample.png)

See [here](https://github.com/angelozerr/tern.java/wiki/Tern-Linter) for more informations.

# Grunt & Gulp support

[JavaScript Build Eclipse](https://github.com/angelozerr/jsbuild-eclipse/wiki/Getting-Started) is a set of plugins based on [tern.java](https://github.com/angelozerr/tern.java) which gives support for [Grunt](http://gruntjs.com/) and [Gulp](http://gulpjs.com/) (and more?). It provides the `Build Explorer` view which looks like the `Ant` view. The `Build Explorer` displays in a tree the tasks : 

![Build file View](https://github.com/angelozerr/jsbuild-eclipse/wiki/images/BuildFileView_Overview.png)

With the `Build Explorer`, you can :

 * `display in a tree, tasks and targets` from `Gruntfile.js` / `glupfile.js`.
 * `execute task/target` with Eclipse launch by double clicking in the task / target item of the tree.
 * `navigate to the definition of a task or target`: opens the Gruntfile.js / glupfile.js and selects the location where task/target is declared. 

To collect tasks / targets from `Gruntfile.js` / `glupfile.js`, [tern.java](https://github.com/angelozerr/tern.java) is used : 

 * [tern-grunt](https://github.com/angelozerr/tern-grunt) : a tern plugin which adding support for [Grunt](http://gruntjs.com/).
 * [tern-gulp](https://github.com/angelozerr/tern-gulp) : a tern plugin which adding support for [Gulp](http://gulpjs.com/).
 
Those tern plugins are used too for JavaScript editor completion : 

![grunt completion](https://github.com/angelozerr/jsbuild-eclipse/wiki/images/GruntCompletion.png)

# YUI / AlloyUI Improvement

YUI / AlloyUI tern plugins was improved with the following features : 

 * completion for object literal : 

![YUI completion object literal](images/EclipseIDE_YUICompletionForY_AceEditorAttributes.png)
 
 * completion for available modules : 

![YUI Completion module](images/EclipseIDE_YUICompletionForYUseModules.png)

 * validation module (which is available if you enable the (Semantic) [Lint](https://github.com/angelozerr/tern.java/wiki/Tern-Linter-Lint) linter) : 

![YUI validation module](images/EclipseIDE_YUIValidationForYUseModules.png)

# Google Maps Improvement

[Google Maps JavaScript Api support](https://github.com/angelozerr/tern.java/wiki/Tern-&-Google-Maps-support) was improved with the following features : 

 * completion for object literal : 

![GMaps Object literal completion](images/EclipseIDE_GMapsObjectLiteralCompletion.png)
 
 * validation for object literal (which is available if you enable the (Semantic) [Lint](https://github.com/angelozerr/tern.java/wiki/Tern-Linter-Lint) linter) : 

![GMaps Object literal validation](images/EclipseIDE_GMapsObjectLiteralValidation.png)
 