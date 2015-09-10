[tern](http://ternjs.net/) provides a support for **ES6** with [ecma6.json](https://github.com/marijnh/tern/blob/master/defs/ecma6.json). It uses [acorn](https://github.com/marijnh/acorn) parser which is able to parse **ES6** JavaScript code and provides completion, hyperlink for ES6 code.

You can play with the [online demo](ternjs.net/es6/doc/demo/#ES6) to see the Tern ES6 support.

After [installing](Installation-Update-Site) and [converting your project as Tern Project](Tern-Eclipse-IDE#convert-to-tern-project), go at [Tern project property](Tern-Eclipse-IDE#tern-project-properties), click on **Tern** item and select the **ECMAScript 6** `version`: 

![Select ECMAScript version](images/EclipseIDE_ECMAScriptSelectVersion.png)

# ES6 Features

Here a list of ES6 features:

- [Modules support](Tern-&-ECMAScript-Modules-support)
- [Class support](Tern-&-ECMAScript-Class-support)
- [Promise](Tern-&-ECMAScript-Promise-support)

TODO explain more features like template string, tuple, etc   

# JSDT Limitation

The tern-es6 support provides completion, hyperlink, navigation for ECMASCript 6, but not syntax coloration. JSDT should be improved for:

 * **Syntax coloration for ES6**. See [[ES6] Support for ECMAScript 6 syntax coloration (bug 477030)](https://bugs.eclipse.org/bugs/show_bug.cgi?id=477030).

 * **Validator for ES6**. See [[ES6] Support for ECMAScript 6 validation (bug 477031)](https://bugs.eclipse.org/bugs/show_bug.cgi?id=477031).
 
To fix the problem with Validator, you can remove for the moment the JavaScript Nature (JSDT) from your project and use [Tern Linters](Tern-Linter). 