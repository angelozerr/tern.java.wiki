Here's a list of the most noteworthy things in the tern.java 0.10.0 release which will be available for download at ?. You can see [issues for 0.10.0](https://github.com/angelozerr/tern.java/milestones/0.10.0) 

# YUI & AlloyUI modules

YUI and AlloyUI tern plugins supports now completion and validation for both **modules** (eg : `aui-tree`) and **submodules** (eg : `aui-tree-data`) : 

![YUI submodules completion](images/EclipseIDE_YUICompletionForYUseSubModules.png)

# Completion guess

Your project uses somes tern modules. For instance if you use browser support and you execute the completion like this : 

![Completion guess true](images/EclipseIDE_CompletionGuessWithTrue.png)

You can see methods of `getElement` of DOM node in the completion although the `a` variable is not a DOM node, why? It's because default [guess of completion](http://ternjs.net/doc/manual.html#req_completions) :

```
When completing a property and no completions are found, Tern will use some heuristics to try and return some properties anyway. Set this to false to turn that off.
```

Now you can change the guess value with `Tern / Completion` project properties : 

![Completion guess true](images/EclipseIDE_CompletionGuessPreferences.png)

If you execute completion, you will see none result : 

![Completion guess false](images/EclipseIDE_CompletionGuessWithFalse.png)