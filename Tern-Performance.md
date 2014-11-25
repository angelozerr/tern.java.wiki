# Tern Performance 

 * tern script path should be well configured : 

  * don't parse the whole JS files of your project
  * don't parse JS files like Angular, Express, etc if you have a tern plugin for that.
  * pay attention with JSDT Include Path of your project (tern uses it to know script path, so you could parse the whole JS files of your project), you could have problem of performance (if you get for instance a lot of JS files with npm)