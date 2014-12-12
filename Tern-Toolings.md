Tern Toolings are for helping with extending Tern IDE,
and for advanced Tern IDE users.

# Tern Wizards

Tern IDE provides several wizards : 
 
![Tern Wizard](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_TernWizard.png)

### Tern JSON type definitions

This wizard gives you the capability to create a Tern [JSON type definition](http://ternjs.net/doc/manual.html#typedef) file.

### Tern (Server) plugins

This wizard gives you the capability to create a Tern [Server plugin](http://ternjs.net/doc/manual.html#plugins) file.

See [Creating Tern Plugins](Creating-Tern-Plugins) for more informations.

# Tern Web Browser (Editor) Wizards

Tern IDE provides wizards to create an Web Browser HTML editors like [Eclipse Orion](http://www.eclipse.org/orion/), [CodeMirror](http://codemirror.net/) or [Ace](http://ace.c9.io/)
 with [Tern](http://ternjs.net/) : 

![Tern Wizard Web Browser](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_WizardTernWebBrowser.png)

## Wizard for Tern with Orion

Select Orion editor : 

![Tern Wizard Web Browser Select Orion](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_WizardTernWebBrowserSelectOrion.png)

Select JSON type definition : 

![Tern Wizard Web Browser Select def](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_WizardTernWebBrowserSelectDef.png)

Select server plugin : 

![Tern Wizard Web Browser Select plugin](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_WizardTernWebBrowserSelectPlugin.png)

Select a container where you wish to generate the Orion editor index.html : 

![Tern Wizard Web Browser Orion editor](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_WizardTernWebOrionEditor.png)

Finish button generates Orion editor :  

![Tern Wizard Web Browser index.html](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_WizardTernWebIndexHTML.png)

If you open the generated index.html in your browser, you will see Orion editor and completion available with Ctrl+Space : 

![Tern Wizard Web Browser completion](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_WizardTernWebbrowserOrionBrowserCompletion.png)

Completion will use JSON type definition and server plugin taht you have selected. Here a screenshot with AngularJS that it has been selected :  

![Tern Wizard Web Browser completion](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_WizardTernWebbrowserOrionAngularCompletion.png)

Glue between tern and Orion is managed with [tern.orion](https://github.com/angelozerr/tern.orion).

## Wizard for Tern with CodeMirror

You can generate CodeMirror editor too (see explanation with Orion).

Glue between tern and Ace is managed with the official CodeMirror tern addon.

## Wizard for Tern with Ace

You can generate Ace editor too (see explanation with Orion).

Glue between tern and Ace is managed with [tern.ace](https://github.com/angelozerr/tern.ace). 