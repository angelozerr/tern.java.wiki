Here's a list of the most noteworthy things in the tern.java 0.9.0 release which will be available for download at ?. You can see [issues for 0.9.0](https://github.com/angelozerr/tern.java/issues?milestone=7&page=1&state=closed)

# Asynch tern completion

When your project have a lot of JavaScript files, it can take a long time for Tern to parse and analyse all of them. To avoid freeze of the UI when you try to open completion proposals, parsing and analysis of your JavaScript files is now done asynchronously with a Job. Additionally, all files from the script path are being uploaded to the server when you first open the file, so that you need to wait even less for the first completion proposals to appear.

When Tern server is parsing and analysing JavaScript files for a long time, completion proposals list shows now a message tell that Tern server is still working :

 * here a screenshot when completion calculation takes time: 
 
![Completion calculation](images/EclipseIDE_TernSynchFileCompletionToLongToCalculate.png)

* here a screenshot when Tern server is processing: 

![Completion server processing](images/EclipseIDE_TernSynchFileCompletionServerProcessing.png)
 