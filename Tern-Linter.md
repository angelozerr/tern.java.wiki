# Tern Linter (Validator)

Since [0.9.0](https://github.com/angelozerr/tern.java/wiki/New-and-Noteworthy-0.9.0), Tern IDE provides several linter to validate your JavaScritpt files : 

 * [Lint](Tern-Linter-Lint) which is a semantic linter.
 * [ESLint](Tern-Linter-ESLint).
 * [JSHint](Tern-Linter-JSHint).
 * [JSCS](Tern-Linter-JSCS). ( JSCS is JavaScript Code Style checker http://jscs.info/ )
  
Tern linter is able to use those linter : 

 * as you are typing on the JavaScript Editor
 * when you save your JavaScript files if TernBuilder is activated (See Tern -> Validation).
 
You can combine several linter.

Each linter are tern plugin which are executed with node.js. The goal of tern linter is to provide the capability to add your own linter (ex : JSLint) easily (it's almost possible).  See [Issue 244](https://github.com/angelozerr/tern.java/issues/244)

# Improvment 

 * TernBuilder.
 * Tern Script path to ignore JavaScript files to ignore.
 * Tern Hover Problem : when there is an error text is highligted but hover doesn't show the error (it shows the doc of the hovered text). See [Issue 245](https://github.com/angelozerr/tern.java/issues/245)