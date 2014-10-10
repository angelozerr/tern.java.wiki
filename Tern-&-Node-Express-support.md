[tern-node-express](https://github.com/angelozerr/tern-node-express) provides the [node-express](https://github.com/angelozerr/tern-node-express/node-express.js) Tern plugin which gives a support for [Node.js](http://nodejs.org/).

After installing and converting your project as Tern Project (see [Tern-Eclipse-IDE](https://github.com/angelozerr/tern.java/wiki/Tern-Eclipse-IDE)), open Project Properties, click on **Tern / Modules** item and select the **node** tern plugin : 

![Check Node Plugin](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_NodeJSCheckNodePlugin.png)

After that you can benefit with Node.js completion on require : 

![Require Completion](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_NodeJSCompletionOnRequire.png)

Tern is able to know the module of teh require and if you write require('fs'), you can benefit from fs functions completions : 

![FS Completion](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_NodeJSCompletionOnFSReadFile.png)

Tern is able to know the type of the function argument and you can benefit from err functions completion : 

![jQuery](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_NodeJSCompletionOnErr.png)