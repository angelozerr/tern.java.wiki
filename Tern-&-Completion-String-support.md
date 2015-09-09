[String completion plugin](http://ternjs.net/doc/manual.html#plugin_complete_strings) will gather (short) strings in your code, and completing when inside a string will try to complete to previously seen strings. Takes a single option, maxLength, which controls the maximum length of string values to gather, and defaults to 15.

![Completion String](images/EclipseIDE_CompletionString.png)

To activate this mode, you must check the Guess Completion tern plugin. After [installing](Installation-Update-Site) and [converting your project as Tern Project](https://github.com/angelozerr/tern.java/wiki/Tern-Eclipse-IDE#convert-to-tern-project), go at [Tern project property](Tern-Project-Properties), click on **Tern / Modules** item and select the **Completion String** tern plugin : 

![tern completion](images/EclipseIDE_CompletionStringCheckPlugin.png)

After that you can benefit with string completion : 

![Completion String](images/EclipseIDE_CompletionString.png)