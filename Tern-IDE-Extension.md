# Extension points

## ternNatureAdapters

This will allow Tern.java to be seamlessly integrated to other products. See [issue 38](https://github.com/angelozerr/tern.java/pull/38) and [issue 99](https://github.com/angelozerr/tern.java/issues/99#issuecomment-48016895) for discussion about this extension point.

Other products may declare a custom project nature to be treated as a Tern nature by adding the following extension into some plugin.xml with 
**tern.eclipse.ide.core.ternNatureAdapters** extension point.

Here a sample with **ternAdaptToNature** which adds automaticly tern nature for each project which have **org.nodeclipse.ui.NodeNature** nature and configure
the **.tern-poject** with **node** tern module :
	
	<extension point="tern.eclipse.ide.core.ternNatureAdapters">
	    <ternAdaptToNature
	        id="org.nodeclipse.ui.nature"
	        name="NodeclipseTernNatureCapability" >
	        <defaultModules>
	            <module name="node" withDependencies="true"/>
	        </defaultModules>
	    </ternAdaptToNature>
	</extension>
	
where ternAdaptToNature/@id is the nature to check to consider the project as tern project.

This extension point avoids :

 * configuring your node project with the menu item **Convert to Tern project...**
 * select **node** tern module in your project properties Tern -> Modules.
 
Note that you can do the same thing with ternAdaptToNature/@class : 

	<extension point="tern.eclipse.ide.core.ternNatureAdapters">
	    <ternAdaptToNature
	        id="org.nodeclipse"
	        name="NodeclipseTernNatureCapability"
	            class="org.nodeclipse.ui.nature.NodeclipseTernNatureCapability" >
	        <defaultModules>
	            <module name="node" withDependencies="true"/>
	        </defaultModules>
	    </ternAdaptToNature>
	</extension>

where org.nodeclipse.ui.nature.**NodeclipseTernNatureCapability** looks like this : :

	package org.nodeclipse.ui.nature;
	
	import org.eclipse.core.resources.IProject;
	import org.eclipse.core.runtime.CoreException;
	
	import tern.eclipse.ide.core.ITernNatureCapability;
	
	public class NodeclipseTernNatureCapability implements ITernNatureCapability {
	
		@Override
		public boolean hasTernNature(IProject project) throws CoreException {
			return project.hasNature("org.nodeclipse.ui.NodeNature");
		}	
	}	