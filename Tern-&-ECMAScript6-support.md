[tern](http://ternjs.net/) provides a support for **ES6** with [ecma6.json](https://github.com/marijnh/tern/blob/master/defs/ecma6.json). It uses [acorn](https://github.com/marijnh/acorn) parser which is able to parse **ES6** JavaScript code.

After installing and converting your project as Tern Project (see [Tern-Eclipse-IDE](https://github.com/angelozerr/tern.java/wiki/Tern-Eclipse-IDE)), open Project Properties, click on **Tern / Modules** item and select the **ECMAScript** `module` and **6** `version`:  

![Select ECMAScript Module](images/EclipseIDE_ECMAScriptCheckModule.png)

# ES6 module support

Please sponsor [@marijnjh](https://github.com/marijn) in order to [tern supports ES6 module](https://github.com/marijnh/tern/issues/559#issuecomment-126207963)

# Promise

[ECMAScript 6](https://developer.mozilla.org/en-US/docs/Web/JavaScript/New_in_JavaScript/ECMAScript_6_support_in_Mozilla) provides [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) object. If you select `ECMAScript 6` module, Tern provides completion for this object : 

![ECMAScript6 Promise Completion](images/EclipseIDE_ECMAScript6PromiseCompletion.png)

Tern is able to discover the type of the Promise value : 

![ECMAScript6 Promise Completion](images/EclipseIDE_ECMAScript6PromiseResolveCompletion.png)

You can benefit with `Promise#then` value completion : 

![Promise Then](images/EclipseIDE_ECMAScript6PromiseThenCompletion.png)

See [promise.js tests](https://github.com/marijnh/tern/blob/master/test/cases/promise.js) to know the other Promise features that tern can support.