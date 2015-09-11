# Tern Performance

When you have a **lot of JavaScript files** in your project, you can have **performance problem** with tern like [Regular freeze of UI ](https://github.com/angelozerr/angularjs-eclipse/issues/109). If you use bower, npm, etc tooling, you can download a lot of JavaScript files in your project (and perhaps you need not).

To have a good performance, here rules that you must follow : 

 * **don't parse JavaScript libraries** like jquery, angular, express, etc, if you have a tern plugin which support the JavaScript framework.
 * **don't parse the whole JavaScript files** of your project. Parse only JavaScript files that you need.

In tern.java, the parse of the JavaScript files is done the first time (when tern server is started) when tern completion, hyperlink, validation, hover is done. To know which JavaScript files must be parsed by tern, tern.java uses [tern script path](Tern-Script-Path) that you must configure. 

tern script path can be configured : 

 * at hand
 * automatically by using JSDT Install Path.

# Which version of tern.java?

tern.java improves the problem of freeze in each release. So you must install [last version of tern.java](Installation-Update-Site):

 * [1.0.0](New-and-Noteworthy-1.0.0) provides the capability to [exclude path](Tern-Script-Path#includeexclude-tern-script-paths).
 * [0.9.0](New-and-Noteworthy-1.0.0) provides [Async tern completion](New-and-Noteworthy-0.9.0#async-tern-completion) to avoid freezing Eclipse when tern completion takes a long time.

# Improvement ideas

 * idea to improve performance: use **tern condense** to analyze the first time a lot of js files and generate the result of the analyze with tern condense in file system. The second starts of tern server will use those result of analyze coming from file system