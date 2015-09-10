[tern](http://ternjs.net/) provides a support for **ES5** with [ecma5.json](https://github.com/marijnh/tern/blob/master/defs/ecma5.json). It uses [acorn](https://github.com/marijnh/acorn) parser which is able to parse **ES5** JavaScript code.

After [installing](Installation-Update-Site) and [converting your project as Tern Project](Tern-Eclipse-IDE#convert-to-tern-project), go at [Tern project property](Tern-Eclipse-IDE#tern-project-properties), click on **Tern** item and select the **ECMAScript 5** `version`: 

![Select ECMAScript version](images/EclipseIDE_ECMAScriptSelectVersion5.png)

# Array

ECMAScript 5 gives the capability to provide completion for Array : 
 
![ECMAScript Completion Array](images/EclipseIDE_ECMAScriptArrCompletion.png)

In this sample, `arr` is an Array of number, the completion for `elt` item provides Number methods : 
   
![ECMAScript Completion ForEach Array](images/EclipseIDE_ECMAScriptArrForEachCompletion.png)