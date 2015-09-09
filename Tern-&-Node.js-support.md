[tern.js](http://ternjs.net/) provides the [node](https://github.com/marijnh/tern/blob/master/plugin/node.js) Tern plugin which gives a support for [Node.js](http://nodejs.org/).

After [installing](Installation-Update-Site) and [converting your project as Tern Project](Tern-Eclipse-IDE#convert-to-tern-project), go at [Tern project property](Tern-Eclipse-IDE#tern-project-properties), click on **Tern / Modules** item and select the **node** tern plugin : 

![Check Node Plugin](images/EclipseIDE_NodeJSCheckNodePlugin.png)

After that you can benefit with Node.js completion on require : 

![Require Completion](images/EclipseIDE_NodeJSCompletionOnRequire.png)

and completion for module : 

![node.js completion module](images/EclipseIDE_NodeJSCompletionOnRequireModule.png)

Tern is able to know the module of the require and if you write require('fs'), you can benefit from fs functions completions : 

![FS Completion](images/EclipseIDE_NodeJSCompletionOnFSReadFile.png)

Tern is able to know the type of the function argument and you can benefit from err functions completion : 

![error](images/EclipseIDE_NodeJSCompletionOnErr.png)

## Node Lint

If you select Node lint, you can benefit with validation for require module : 

![node lint](images/EclipseIDE_NodeJSLintOnRequireModule.png)