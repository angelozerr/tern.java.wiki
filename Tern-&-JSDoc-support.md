[tern.js](http://ternjs.net/) provides the [doc_comment](https://github.com/marijnh/tern/blob/master/plugin/doc_comment.js) tern plugin which gives a support for [JSDoc](http://usejsdoc.org/).

After [installing](Installation-Update-Site) and [converting your project as Tern Project](Tern-Eclipse-IDE#convert-to-tern-project), go at [Tern project property](Tern-Eclipse-IDE#tern-project-properties), go at [Tern project property](Tern-Eclipse-IDE#tern-project-properties), click on **Tern / Modules** item and select the **JSDoc Support** tern plugin : 

![Check JSDoc Plugin](images/EclipseIDE_JSDocCheckPlugin.png)

After that, tern can use the [JSDoc tags](http://usejsdoc.org/#block-tags). Here a sample which assign the `test` variable as `String` type by using [@type](http://usejsdoc.org/tags-type.html) : 

![JSDoc String type](images/EclipseIDE_JSDocStringDocType.png)

# Options 

The JSDoc support can be configured with several options.

## strong option

The `strong` option `can be set to true to assign a higher-than-default weight to the types it finds in comments, and thus overrides inferred types`.

Takes a sample. If you assign the `test` variable with a number value, `test` has 2 types : 

 * `String` coming from the JSDoc.
 * `Number` coming from the written code assignment.

![Several types without strong](images/EclipseIDE_JSDocStringDocTypeAndNumberType.png)
 
If you wish to ignore the type coming from the written code assignment and just use the type coming from the JSDoc, you must check the `strong` option : 

![Check Strong option](images/EclipseIDE_JSDocStrongOption.png)

After that, your `test` variable will have just types coming from JSDoc (the `toExponential` method doesn't appear in the completion popup): 

![Several types with strong](images/EclipseIDE_JSDocStringDocTypeAndNumberTypeWithStrong.png)

# Validation

To validate your JavaScript files with JSDoc annotations, you must : 

* Check [Lint](Tern-Linter-Lint).
* Check [JSDoc support](Tern-&-JSDoc-support).
* Check [strong](#strong-option) option.
 
After that, the [Lint](Tern-Linter-Lint) validator is able to validate your JavaScript files by using JSDoc annotations : 

## Assignment validation

Here a sample with assignment type error :   

![Validation with JSDoc](images/EclipseIDE_JSDocValidationTypeMismatch.png) 

## Function call validation

Here a sample with function parameter type error:

![Validation with JSDoc](images/EclipseIDE_JSDocValidationInvalidArgument.png)