# Promise

[ECMAScript 6](https://developer.mozilla.org/en-US/docs/Web/JavaScript/New_in_JavaScript/ECMAScript_6_support_in_Mozilla) provides [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) object. If you select `ECMAScript 6` module, Tern provides completion for this object : 

![ECMAScript6 Promise Completion](images/EclipseIDE_ECMAScript6PromiseCompletion.png)

Tern is able to discover the type of the Promise value : 

![ECMAScript6 Promise Completion](images/EclipseIDE_ECMAScript6PromiseResolveCompletion.png)

You can benefit with `Promise#then` value completion : 

![Promise Then](images/EclipseIDE_ECMAScript6PromiseThenCompletion.png)

See [promise.js tests](https://github.com/marijnh/tern/blob/master/test/cases/promise.js) to know the other Promise features that tern can support.