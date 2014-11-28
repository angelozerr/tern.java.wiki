Here's a list of the most noteworthy things in the tern.java 0.7.0 release which will be available for download on ?. You can see [issues for 0.7.0](https://github.com/angelozerr/tern.java/issues?milestone=5&page=1&state=closed)

# Advanced Completion

## generate anonymous function

When a completion item defines a function which have a function, parameter, the applied completion generate an anonymous function.

For instance if you apply `Node#addEventListener(type: string, listener: fn(e: +Event), capture: bool)` : 

![Elt completion](images/EclipseIDE_AdvancedCompletionOnElt.png)

it generates `addEventListener` parameters and an anonymous function for `listener` parameter with a `e` parameter :   

![Apply completion](images/EclipseIDE_AdvancedCompletionApplyAddEventListener.png)

For more information, please read [here](https://github.com/angelozerr/tern.java/wiki/Tern-Advanced-Completion)

# Tern modules support

Tern 0.7.0 support now 3 node.js libraries.

## Node.js Express

Add a support for [express web application framework for node support] :

![Express Completion](images/EclipseIDE_NodeExpressCompletion.png)

For more information, please read [Node.js Express](Tern-&-Node-Express-support).

## Node.js MongoDB Native

Add a support for [Mongo DB Native NodeJS Driver](http://mongodb.github.io/node-mongodb-native/) :

![MongoDB Native Completion](images/EclipseIDE_NodeMongoDBNativeCompletion.png)

For more information, please read [Node.js MongoDB Native](Tern-&-Node-MongoDB-Native-support).

## Node.js Mongoose

Add a support for[Mongoose](http://mongoosejs.com/) :

![Mongoose Completion](images/EclipseIDE_NodeMongooseCompletion.png)

For more information, please read [Node.js Mongoose](Tern-&-Node-Mongoose-support).

## tabris.js

Add a support for [tabris.js](https://github.com/eclipsesource/tabris-js) :

![Tabris Completion](images/EclipseIDE_TabrisCompletion.png)

For more information, please read [tabris.js support](Tern-&-Tabris-support).

## Lint "Unused variable/function")

[Lint (Validation)](Tern-&-Validation) was improved to validate :

 * **unused variable**  : 

![Unused variable](images/EclipseIDE_LintUnusedVariable.png)

* **unused function**  :

![Unused function](images/EclipseIDE_LintUnusedFunction.png)

Please read [Validation Rules](https://github.com/angelozerr/tern-lint/wiki/Validation-Rules) to know what this tern lint is able to validate.

## Modules label

Tern modules shows a custom label instead of using the tern module name : 

![Modules label](images/0.7.0/TernModulesLabel.png)

# Tern Hover

## Open declaration

When hover is opened you can click on the left icon to open the declaration of the hovered expression (like JDT):

![Open declaration](images/0.7.0/TernHoverOpenDeclaration.png)

## Clickable origin

Tern hover which displays **Origin** becomes **clickable** to open the given file with click : 

![Clickable origin](images/0.7.0/TernHoverClickableOrigin.png)