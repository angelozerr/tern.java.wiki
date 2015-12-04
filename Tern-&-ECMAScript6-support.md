[tern](http://ternjs.net/) provides a support for **ES6** with [ecma6.json](https://github.com/marijnh/tern/blob/master/defs/ecma6.json). It uses [acorn](https://github.com/marijnh/acorn) parser which is able to parse **ES6** JavaScript code.

You can play with the [online demo](http://ternjs.net/doc/demo/#ES6) to see the Tern ES6 support.

After [installing](Installation-Update-Site) and [converting your project as Tern Project](Tern-Eclipse-IDE#convert-to-tern-project), go at [Tern project property](Tern-Eclipse-IDE#tern-project-properties), click on **Tern** item and select the **ECMAScript 6** `version`: 

![Select ECMAScript version](images/EclipseIDE_ECMAScriptSelectVersion.png)

# ES6 Features

Here a list of ES6 features:

- [Modules support](Tern-&-ECMAScript-Modules-support)
- [Class support](Tern-&-ECMAScript-Class-support)
- [Promise](Tern-&-ECMAScript-Promise-support)    

# JSDT Limitation

At first please read https://gist.github.com/vrubezhny/18afdbf1194b59604c7d#file-wtp-jsdt-development-txt

For ES6 support, JSDT have 2 big limitations:

 * Syntax Highlight for ES6.
 * Validator for ES6.
 
To fix the problem with Validator, you can remove for the moment the JavaScript Nature (JSDT) from your project and use [Tern Linters](Tern-Linter). 