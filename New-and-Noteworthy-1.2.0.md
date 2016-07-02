Here's a list of the most noteworthy things in the tern.java 1.2.0 release which is available for download at 16/06/2016. You can see [issues for 1.2.0](https://github.com/angelozerr/tern.java/milestones/1.2.0) 

# ES modules

[ES modules support](Tern-&-ECMAScript-Modules-support) was improved.

## ES Modules validation

If you activate [Lint](Tern-Linter-Lint) linter, you can validate ES modules from, specifiers.

 * from validation

![ES Modules from validation](images/EclipseIDE_ESModulesFromValidation.png)

 * specifier validation

![ES Modules specifier validation](images/EclipseIDE_ESModulesSpecifierValidation.png)

## Modules outline

[Tern Outline](Tern-Outline-support) is able to display ES modules:

![ES Modules outline](images/EclipseIDE_ESModulesOutline.png)


# Linter improvement

## JSHint

[JSHint support](Tern-Linter-JSHint) was improved.

## Update .jshintrc on the fly

You can update .jshintrc config and if you change the content of JavaScript editor, the new config is used (TODO: refresh editor when .jshintrc is changed and saved).

## Error/Warning

Error/Warning are improved.

## ESLint

[ESLint support](Tern-Linter-ESLint) was improved.

## Update eslint.json on the fly

You can update eslint.json config and if you change the content of JavaScript editor, the new config is used (TODO: refresh editor when eslint.json is changed and saved).

### Highlight improvement

[ESLint doesn't support range location](https://github.com/eslint/eslint/issues/3307), so you can just highlight error just with one character, but tern-eslint hacks it to support range:

![ESLint syntax error](images/1.2.0/ESLintSyntaxErrorHighlight.png)

You can update eslint.json config and if you change the content of JavaSCript editor, the new config is used (TODO: refresh editor when eslint.json is changed and saved).

### Quick Fix

ESLint provides [rules that support fixes]( http://eslint.org/docs/rules/). tern.java can use those fixes for `Quick Fix`:

![ESLint Quick Fix](images/EclipseIDE_ESLintQuickFix.gif)