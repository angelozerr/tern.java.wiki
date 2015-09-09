[tern-jquery-extension](https://github.com/angelozerr/tern-jquery-extension) provides a tern plugin which is able to use tern inside HTML and provides advanced features for [jQuery](Tern-&-jQuery-support) like completion, hyperlink, validation for : 

 * CSS selectors:

![jQuery Extension Completion](images/EclipseIDE_jQueryExtensionCSSSelectorsCompletion.png)

After [installing](Installation-Update-Site) and [converting your project as Tern Project](Tern-Eclipse-IDE#convert-to-tern-project), go at [Tern project property](Tern-Eclipse-IDE#tern-project-properties), click on **Tern / Modules** item and select the **jQuery Extension** tern plugin ([ECMAScript](Tern-&-ECMAScript-support), [jQuery](Tern-&-jQuery-support), [Browser](Tern-&-Browser-support), [Browser Extension](Tern-&-Browser-Extension-support) tern plugins must be selected too) : 

![Check jQuery Extension Plugin](images/EclipseIDE_jQueryExtensionCheckPlugin.png)

# CSS Selectors

## Completion for CSS Selectors

![jQuery Extension Completion](images/EclipseIDE_jQueryExtensionCSSSelectorsCompletion.png)

## Hyperlink for CSS Selectors

You can go at definition to HTML element id.

![jQuery Extension Hyperlink](images/EclipseIDE_jQueryExtensionCSSSelectorsHyperlink.png)

## Validation for CSS Selectors

If you activate [tern-lint](Tern-Linter-Lint) you will benefit with validation for CSS selectors syntax validation : 

![jQuery Extension Validation](images/EclipseIDE_jQueryExtensionCSSSelectorsValidation.png)