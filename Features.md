# JSDT Editor

Tern.java extends the JSDT plugins to use tern completion, hyperlinks with the JSDT JavaScript Editor. 

Note : it should be possible to extend other JavaScript editor with tern by developing an Eclipse plugin.

Completion on javascript elements like array :

![JS Completion Array](https://github.com/angelozerr/angularjs-eclipse/wiki/images/JSCompletionArray.png)

# Hyperlink

Ctrl+Click on any javascript elements (variable, function) open hyperlink : 

![JS Hyperlink](https://github.com/angelozerr/angularjs-eclipse/wiki/images/JSTernHyperlink1.png)

If you select "Tern - Go to definition", tern is used to search and select the javascript definition:

![JS Hyperlink](https://github.com/angelozerr/angularjs-eclipse/wiki/images/JSTernHyperlink2.png)

It works too if your variable, functions is defined on other files (if script path is well configured).