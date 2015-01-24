tern supports :

 * **ECMAScript 5** with [ecma5.json](https://github.com/marijnh/tern/blob/master/defs/ecma5.json).
 * **ECMAScript 6** with [ecma6.json](https://github.com/marijnh/tern/blob/master/defs/ecma6.json).

After installing and converting your project as Tern Project (see [Tern-Eclipse-IDE](https://github.com/angelozerr/tern.java/wiki/Tern-Eclipse-IDE)), open Project Properties, click on **Tern / Modules** item and select the **ECMAScript** tern module and the version : 

![Select ECMAScript Module](images/EclipseIDE_ECMAScriptCheckModule.png)

# ECMAScript 5

ECMAScript 5 gives the capability to provide completion for Array : 
 
![ECMAScript Completion Array](images/EclipseIDE_ECMAScriptArrCompletion.png)

In this sample, `arr` is an Array of number, the completion for `elt` item provides Number methods : 
   
![ECMAScript Completion ForEach Array](images/EclipseIDE_ECMAScriptArrForEachCompletion.png)


# ECMAScript 6

[ECMAScript 6](https://developer.mozilla.org/en-US/docs/Web/JavaScript/New_in_JavaScript/ECMAScript_6_support_in_Mozilla) provides [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) object. If you select `ECMAScript 6` module, Tern provides completion for this object : 

![ECMAScript6 Promise Completion](images/EclipseIDE_ECMAScript6PromiseCompletion.png)

Tern is able to discover the type of the Promise value : 

![ECMAScript6 Promise Completion](images/EclipseIDE_ECMAScript6PromiseResolveCompletion.png)