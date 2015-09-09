[tern](http://ternjs.net/) provides a support for **ES5** with [ecma5.json](https://github.com/marijnh/tern/blob/master/defs/ecma5.json). It uses [acorn](https://github.com/marijnh/acorn) parser which is able to parse **ES5** JavaScript code.

After [installing](Installation-Update-Site) and [converting your project as Tern Project](https://github.com/angelozerr/tern.java/wiki/Tern-Eclipse-IDE#convert-to-tern-project), go at [Tern project property](Tern-Project-Properties), click on **Tern / Modules** item and select the **ECMAScript** `module` and **5** `version`: 

![Select ECMAScript Module](images/EclipseIDE_ECMAScriptCheckModule.png)

# Array

ECMAScript 5 gives the capability to provide completion for Array : 
 
![ECMAScript Completion Array](images/EclipseIDE_ECMAScriptArrCompletion.png)

In this sample, `arr` is an Array of number, the completion for `elt` item provides Number methods : 
   
![ECMAScript Completion ForEach Array](images/EclipseIDE_ECMAScriptArrForEachCompletion.png)