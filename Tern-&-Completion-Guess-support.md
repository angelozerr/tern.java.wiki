[tern-guess-types](https://github.com/angelozerr/tern-guess-types) gives the capability to guess parameter types when completion is applied.

When completion is applied, it's possible to open a second completion with variable which matches the type of the parameter function : 

![Completion applied](images/EclipseIDE_GuessTypesCompletionApplied.png)

To activate this mode, you must check the Guess Completion tern plugin. After [installing](Installation-Update-Site) and [converting your project as Tern Project](https://github.com/angelozerr/tern.java/wiki/Tern-Eclipse-IDE#convert-to-tern-project), go at [Tern project property](Tern-Project-Properties), click on **Tern / Modules** item and select the **Completion Guess** tern plugin : 

![tern completion](images/EclipseIDE_GuessTypesCheckPlugin.png)

After that, when you open a completion : 

![tern completion](images/EclipseIDE_GuessTypesTernCompletion.png)

and you apply a completion item (here `addEventListener`), guess type opens a second popup with variables. In this case `string` variables are shown, 
because the first parameter of `addEventListener` is `string` type : 
 
![Completion applied](images/EclipseIDE_GuessTypesCompletionApplied.png)