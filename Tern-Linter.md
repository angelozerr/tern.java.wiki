# Tern Linter (Validator)

Tern IDE provides several linter to validate your JavaScritpt files : 

 * [Lint](Tern-Linter-Lint) which is a semantic linter.
 * [ESLint](Tern-Linter-ESLint).
 * [JSHint](Tern-Linter-JSHint).
 
Tern linter is able to use those linter : 

 * as you are typing on the JavaScript Editor
 * you can combine several linter.
 * when you save your JavaScript files if TernBuilder is activated (See Tern -> Validation).
 
Each linter are tern plugin which are executed with node.js. The goal of tern linter is to provide the capability to add your own linter (ex : JSLint) easily (it's almost possible). 

# Improvment 

 * TernBuilder.
 * Tern Script path to ignore JavaScript files to ignore.
 * Tern Hover Problem : when there is an error text is highligted but hover doesn't show the error (it shows the doc of the hoveed text).

# What is the difference with jshint-eclipse?

jshint-eclipse provides the capability to validate your JavaScript files with JSHint. Difference with the tern-jshint are : 

 * tern-jshint is able to validate JavaScript files although jshint-eclipse is not able to do that.
 * tern-jshint is executed with node.js although jshint-eclipse is executed with Rhino.
 * tern-jshint highlight the text where there is an error although tern-jshint add just a warning icon.
 * tern-jshint support warning and error (but it cannot be customized today). 
 * TernBuilder must be improved.
 * jshint-eclipse has a powerfull support to match files which must be validated. Tern IDE must improve Tern Script path to ignore files for instance.
 * tern-jshint cannot be customized.

 
(it's the difference with jshint-eclipse which are executed with Rhino).  