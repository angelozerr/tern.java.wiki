Before using Tern IDE features (completion, hyperlink, etc) in JavaScript files, you must configure **Tern Script Path** to load JavaScript of your project. Tern Script Path can be compared to "Java Build Path" in Java context with the JDT Plugin.

Tern Script path can be configured : 

 * at hand
 * automatically by using JSDT Install Path.

# Tern Script Path

There exist 3 kinds of script path : 

 * a) **File** : you can set at hand each JS files which must be loaded or set HTML/JSP files which contains script element to load.
 * b) **Folder** :  you can set the folder which contains your JS files to load. 
 * c) **Project** : you can set a project (which have the tern nature) if you wish to load JS files coming from an external project.

If you use [AngularJS Eclipse](https://github.com/angelozerr/angularjs-eclipse), you can see explanation about Tern script path too [here](See Angular-Explorer-View#define-script-path).

To explain how to configure tern script paths, we use a simple project which contains 2 JS files : 
 
![JS Project](images/EclipseIDE_TernScriptPathsJSProject.png)
 
The first thing you must to do is to configure this project to Tern project :
 
 * with **Configure to Tern Project...** : if you wish to use Tern IDE. This action will add tern and to your project.
 * with **Configure to AngularJS Project...** : if you wish to use [AngularJS Eclipse](https://github.com/angelozerr/angularjs-eclipse). This action will add `.tern-project` file and angular nature to your project.
 
![Configure to Tern Project](images/EclipseIDE_TernScriptPathsConfigureToTernProject.png)
 
After that, if your node.js path is well installed, you can use JS completion : 
 
![Completion on Arr1](images/EclipseIDE_TernScriptPathsCompletionOnArr1.png)
 
In this screenshot, you can see that only arr1 is shown and not arr2, because tern script path is not well configured.
  
### a) File - Tern Script Path
 
In Tern->Script Paths, you can add your JS files with Add File : 
 
![Add File](images/EclipseIDE_TernScriptPathsAddFile.png)
 
If you expand file nodes, you will see the JS files which will be loaded : 
 
![Add File](images/EclipseIDE_TernScriptPathsAddFileExpand.png)
 
If you validate this configuration and you retry to open completion, you will see arr1 and arr2 : 
 
![Completion with Add File](images/EclipseIDE_TernScriptPathsCompletionWithAddFile.png)
 
### b) Folder - Tern Script Path
 
You can do the same thing with "Add Folder" button by selecting your JS folder : 
 
![Add File](images/EclipseIDE_TernScriptPathsCompletionAddFolder.png)
 
If you expand file nodes, you will see the JS files which will be loaded : 
 
![Add Folder](images/EclipseIDE_TernScriptPathsCompletionAddFolderExpand.png)
 
If you validate this configuration and you retry to open completion, you will see arr1 and arr2 : 
 
![Completion with Add Folder](images/EclipseIDE_TernScriptPathsCompletionWithAddFile.png)
 
### c) Project - Tern Script Path

Imagine that you have a second project which hosts JS files that you wish to use in your first project (a commons project which hosts commons JS files) : 

![Commons Project](images/EclipseIDE_TernScriptPathsCommonsProject.png)

This second project must be configured too as tern project otherwise you will not able to use it in the first project. If you click on "Add Project" 
in the first project, you will see that there none project to select.

So you must configure your second project with script paths too : 

![Commons Project to tern project](images/EclipseIDE_TernScriptPathsCommonsProjectToTernProject.png)

In your first project, if you click on "Add Project", you will able to select your second project : 

![Add Project](images/EclipseIDE_TernScriptPathsAddProject.png)
 
If you expand file nodes, you will see the JS files which will be loaded : 
 
![Add Folder](images/EclipseIDE_TernScriptPathsAddProjectExpand.png)
 
If you validate this configuration and you retry to open completion, you will see arr1, arr2 and arr3 : 
 
![Completion with Add Project](images/EclipseIDE_TernScriptPathsCompletionWithAddProject.png)

# JSDT Install Path 

## Include/Exclude Tern script paths

When the completion, hyperlink, hover, validation is executed the first time tern.java load some JavaScript files according your configuration of tern script paths. 

You can have performance problem, for instance if you use bower, npm which `download a lot of JavaScript files` inside `/bower_component` , `/node_modules` folder. Eclipse Mars excludes now by default those folders; tern.java is now able to use it.

To improve performance, now you can `include/exclude JavaScripts files` to load by using `JSDT JavaScript / Include Path` : 

![Include/Exclude path](images/EclipseIDE_TernSciptPathIncludeExcludeWithJSDT.png)