Here's a list of the most noteworthy things in the tern.java 0.9.0 release which will be available for download at ?. You can see [issues for 0.9.0](https://github.com/angelozerr/tern.java/issues?milestone=7&page=1&state=closed)

# Asynch tern completion

When your project have a lot of JavaScript files, the tern parsing and analyse of JavaScript files can take long time. To avoid freezing the UI when completion try to be opened, the parse and analyse of your JavaScript files is done now with a Job.

When this tern parsing and analyse of JavaScript files takes time, compeltion shows now a message in the completion result to tell that tern server is working :

 * here a screenshot when completion calculation takes time: 
 
![Completion calculation](images/EclipseIDE_TernSynchFileCompletionToLongToCalculate.png)

* here a screenshot when tern server is processing: 

![Completion server processing](images/EclipseIDE_TernSynchFileCompletionServerProcessing.png)
 