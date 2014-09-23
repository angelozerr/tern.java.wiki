Here's a list of the most noteworthy things in the tern.java 0.6.0 release which will be available for download on ?. You can see [issues for 0.6.0](https://github.com/angelozerr/tern.java/issues?milestone=4&page=1&state=closed)

# Using JSDT "Include Path" for tern script path

When completion, hover, hyperlink, validation is done the first time, a set of JavaScript files must be posted to the tern server. To do that, you must configure [Tern Script Paths](Tern-Script-Path).

JSDT provides "Include Path" configuration (Class Path like) which looks like to [Tern Script Paths](Tern-Script-Path).

Since 0.6.0, you can configure folders, files, projects which host JavaScript files to post to tern server with the JSDT "Include Path" UI (available if your project is a JSDT JavaScript project): 

![JSDT Include Path](images/0.6.0/EcLipseIDE_JSDTIncludePath.png)

If you go at Tern Script Path, you can check the JSDT "Include Path" is a tern script path too : 

![JSDT Tern Script Path](images/0.6.0/EcLipseIDE_JSDTernScriptPath.png)

# JavaScript Editor

## Completion

Before 0.6.0, tern completions items was displayed after JSDT completion items : 

![JSDT Before Tern](images/0.6.0/EcLipseIDE_JSDTBeforeTernCompletion.png)

Since 0.6.0, tern completions items is displayed before JSDT completion items : 

![JSDT After Tern](images/0.6.0/EcLipseIDE_JSDTAfterTernCompletion.png)

# Tern modules support

## Lint options

Severity of validation rule of the [Lint (Validation)](Tern-&-Validation) can be customized : 

![Lint options](images/0.6.0/EcLipseIDE_TernLintOptions.png)

Please read [Validation Rules](https://github.com/angelozerr/tern-lint/wiki/Validation-Rules) to know what this tern lint is able to validate.

## Google Apps Script

Add Google Apps Script support : 

![Completion on Body](images/EclipseIDE_GASCompletionOnBody.png)

For more information, please read [Google Apps Script](Tern-&-Google-Apps-Script-support)
