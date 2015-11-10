# Tern IDE - Installation

It is recommanded to use the Eclipse JEE distribution because Tern Eclipse IDE works with WebTools and JSDT (extends completion of JSDT), see the [Technical-information](Technical-information) and [issue #29](https://github.com/angelozerr/angularjs-eclipse/issues/29).

* Install Tern Eclipse IDE via the [update site](https://github.com/angelozerr/tern.java/wiki/Installation-Update-Site) or with Marketplace [![Eclipse install](https://marketplace.eclipse.org/sites/all/modules/custom/marketplace/images/installbutton.png)](http://marketplace.eclipse.org/marketplace-client-intro?mpc_install=1784264).
* By default, tern.java uses **embed node.js**, so you can use tern.java out of box, but you can [configure Node.js](https://github.com/angelozerr/tern.java/wiki/Tern-Eclipse-IDE-Node.js). 

# Tern IDE - Configuration

## Convert To Tern Project

![Convert To Tern Project](images/EclipseIDE_ConvertToTernProject.png)

## Tern project properties

**Tern project properties** used to configure tern, is available:

 * in `JavaScript / Tern` if your project has JavaScript Nature (JSDT):
 
![Property with JSDT](images/EclipseIDE_TernProjectPropertiesWithJSDT.png)
 
 * `Tern` if your project has NOT JavaScript Nature (JSDT):
 
![Property without JSDT](images/EclipseIDE_TernProjectPropertiesWithoutJSDT.png)
 
## Configure ECMAScript

With Tern property, you can configure:

 * **ECMAScript version** and if you wish to use [ECMASCript modules](Tern-&-ECMAScript-Modules-support):

![Tern Modules](images/EclipseIDE_ConfigureECMAScript.png)

 * use of [JSDoc support](Tern-&-JSDoc-support).
 
## Configure Tern Modules

Select your tern modules according the JavaScript framework you wish to use ([jQuery](Tern-&-jQuery-support), [Node.js](Tern-&-Node.js-support), etc):

![Tern Modules](images/EclipseIDE_ConfigureTernModules.png)

# Tern features

Once those configuration are done, you can benefit from Tern's auto-completion, hover, hyperlink and validation.

![Tern Completion](images/EclipseIDE_TernjQueryCompletion.png)