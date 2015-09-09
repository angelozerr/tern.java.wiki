[tern](http://ternjs.net/) provides a support for **ES6** with [ecma6.json](https://github.com/marijnh/tern/blob/master/defs/ecma6.json). It uses [acorn](https://github.com/marijnh/acorn) parser which is able to parse **ES6** JavaScript code.

You can play with the [online demo](ternjs.net/es6/doc/demo/#ES6) to see the Tern ES6 support.

After [installing](Installation-Update-Site) and [converting your project as Tern Project](https://github.com/angelozerr/tern.java/wiki/Tern-Eclipse-IDE#convert-to-tern-project), go at [Tern project property](Tern-Project-Properties), click on **Tern** item and select the **ECMAScript 6** `version`: 

![Select ECMAScript Module](images/EclipseIDE_ECMAScriptCheckModule.png)

# ES6 Features

Here a list of ES6 features:

- [Modules support](Tern-&-ECMAScript-Modules-support)
- [Class support](Tern-&-ECMAScript-Class-support)
- [Promise](Tern-&-ECMAScript-Promise-support)    

# JSDT Limitation

 * Syntax Highlight for ES6.
 * Validator for ES6.
 
To fix the problem with Validator, you can remove for the moment the JavaScript Nature (JSDT) from your project and use [Tern Linters](Tern-Linter). 