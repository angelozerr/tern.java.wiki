Here's a list of the most noteworthy things in the tern.java 1.1.0 release which will be available for download at ?. You can see [issues for 1.1.0](https://github.com/angelozerr/tern.java/milestones/1.1.0) 

# Support for ES6

tern-es6 was integrated. You can select `ECMAScript version` with `Tern project property`:

![ECMAScript version](images/EclipseIDE_ECMAScriptSelectVersion.png)

and benefit with [ES6 support](Tern-&-ECMAScript6-support) like [ES modules](Tern-&-ECMAScript-Modules-support).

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

[Tern project properties](Tern-Eclipse-IDE#tern-project-properties) is available:

 * in `JavaScript / Tern` if your project has JavaScript Nature (JSDT):
 
![Property with JSDT](images/EclipseIDE_TernProjectPropertiesWithJSDT.png)
 
 * `Tern` if your project has NOT JavaScript Nature (JSDT):
 
![Property without JSDT](images/EclipseIDE_TernProjectPropertiesWithoutJSDT.png)