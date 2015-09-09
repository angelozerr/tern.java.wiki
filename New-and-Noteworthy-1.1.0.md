Here's a list of the most noteworthy things in the tern.java 1.1.0 release which will be available for download at ?. You can see [issues for 1.1.0](https://github.com/angelozerr/tern.java/milestones/1.1.0) 

# Support for ES6

# Completion Guess

[Completion guess](Tern-&-Completion-Guess-support) was improved for custom guessing.

## node modules

[Node extension](Tern-&-Node-Extension-support) uses completion guess to display required node modules after than `require` function is applied. Type `req`, do Ctrl+Space to open completion, select `require`, this apply completion generates `require(id)` and open a completion with required node modules:

![Completion guess for node modules](images/EclipseIDE_CompletionGuessForNodeModules.gif)

# .tern-project

1.1.0 uses `minimal_json 0.9.4` to format with indentation, `.tern-project` when it is saved.

# Tern Property pages

If project has JavaScript nature (JSDT) : JavaScript/Tern
If project has NOT JavaScript nature (JSDT) : Tern

