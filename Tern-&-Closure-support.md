[tern-closure](https://github.com/google/tern-closure) provides the [closure](https://github.com/google/tern-closure/blob/master/closure.js) tern plugin which provides a support for [Closure Compiler annotations](https://developers.google.com/closure/compiler/docs/js-for-compiler) and the [Closure Library](https://developers.google.com/closure/library/)

After installing and converting your project as Tern Project (see [Tern-Eclipse-IDE](https://github.com/angelozerr/tern.java/wiki/Tern-Eclipse-IDE)), open Project Properties, click on **Tern / Modules** item and select the **closure** tern plugin : 

![Select Closure Plugin](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_ClosureCheckPlugin.png)

After that you can benefit with goog provide/request completion : 

![Goog Completion](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_ClosureCompletionOnGoog.png)

If you need more completion like goog.dom, etc, you need to copy [sources of Closure](https://github.com/google/closure-library/) in your Eclipse project :

![Closure source](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_ClosureCopySource.png)

You must configure this dirs as closure source : 

![Closure source](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_ClosureConfigureGrepDirs.png)

tern-closure uses the Closure sources to provide completion for classes :

![Completion on DOM](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_ClosureCompletionOnDOm.png)

You can use hyperlink to go to the source.   