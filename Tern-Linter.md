# Tern Linter (Validator)

Since [0.9.0](https://github.com/angelozerr/tern.java/wiki/New-and-Noteworthy-0.9.0), Tern IDE provides a `WTP Tern Validator` which uses several linter to validate your JavaScript files : 

 * [Lint](Tern-Linter-Lint) which is a semantic linter.
 * [ESLint](Tern-Linter-ESLint).
 * [JSHint](Tern-Linter-JSHint).
 * [JSCS](Tern-Linter-JSCS). ( JSCS is JavaScript Code Style checker http://jscs.info/ )
  
`WTP Tern Validator` is able to use those linter : 

 * as you are typing on the JavaScript (JSDT), HTML, JSP editors.
 * `Manual/Build` Validation like other WTP Validators (HTML, XML, etc).

Tern linters are tern modules, so to activate validation with those linters, you must just select it (one or several) in the `Tern / Modules` project properties page. So it's possible to validate your JavaScript files with 
[Lint](Tern-Linter-Lint) and [JSHint](Tern-Linter-JSHint) together for instance.

Each linter are tern plugin which are executed with node.js. The goal of tern linter is to provide the capability to add your own linter (ex : JSLint) easily (it's almost possible).  See [Issue 244](https://github.com/angelozerr/tern.java/issues/244)

# Improvment 

 * Tern Script path to ignore JavaScript files to ignore.