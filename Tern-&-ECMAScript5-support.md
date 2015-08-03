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