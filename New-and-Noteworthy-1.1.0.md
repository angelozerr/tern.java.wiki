Here's a list of the most noteworthy things in the tern.java 1.1.0 release which is availabled for download since 11/08/2015. You can see [issues for 1.1.0](https://github.com/angelozerr/tern.java/milestones/1.1.0) 

# Support for ES6

tern-es6 was integrated and provides ES6 features completion, hyperlink. Here a screenshot with ES6 modules completion:

![ES6 modules completion](images/EclipseIDE_ESModulesCompletion.png)

See [ES6 features](https://github.com/angelozerr/tern.java/wiki/Tern-&-ECMAScript6-support) for more information.

# Tern Outline

[Tern Outline](Tern-Outline-support) was improved:

 * to support ES6 features like ES6 class:
 
![Tern Outline - ES6 Class](images/EclipseIDE_TernOutline_ES6Class.png)
 
 * to avoid freezing Eclipse when outline is refreshed with a big JavaScript file.

# Completion Guess

[Completion guess](Tern-&-Completion-Guess-support) was improved for custom guessing.

## Node

[Node extension](Tern-&-Node-Extension-support) uses completion guess to display required node modules after than `require` function is applied. Type `req`, do Ctrl+Space to open completion, select `require`, this apply completion generates `require(id)` and open a completion with required node modules:

![Completion guess for node modules](images/EclipseIDE_CompletionGuessForNodeModules.gif)

# .tern-project

**1.1.0** uses `minimal_json 0.9.4` to format JSON with indentation; `.tern-project` is now saved with indentation:

```json
{
  "plugins": {
    "guess-types": {
      
    },
    "outline": {
      
    }
  },
  "ecmaVersion": 5
}
```

# Tern Property pages

[Tern project properties](Tern-Project-Properties) is available:

 * in `JavaScript / Tern` if your project has JavaScript Nature (JSDT):
 
![Property with JSDT](images/EclipseIDE_TernProjectPropertiesWithJSDT.png)
 
 * `Tern` if your project has NOT JavaScript Nature (JSDT):
 
![Property without JSDT](images/EclipseIDE_TernProjectPropertiesWithoutJSDT.png)

# Phaser support

Add a support for [Phaser](http://phaser.io/) :

![Phaser Object Literal Completion](images/EclipseIDE_PhaserObjectLiteralCompletion.png)

For more information, please read [Phaser](Tern-&-Phaser-support).

# .tern-project editor

A basic editor for `.tern-project` is now available:

![.tern-project editor](images/EclipseIDE_TernProjectEditor.png)

It will be improved in the next version:

 * by using [WTP JSON Editor](https://github.com/angelozerr/eclipse-wtp-json) which will belong to soon to Eclipse WTP to provide completion, coloration, validation. 
 * with several tabs to configure it like PDE MANIFEST.MS editor.

You can add your idea in the [issue 358](https://github.com/angelozerr/tern.java/issues/358)
