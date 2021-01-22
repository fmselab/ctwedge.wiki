## Adding a new module

To add a new module to the framework, open Eclipse and go to:

`File ⇒ New ⇒ New Project`

<p align="center">
<img src="images/new_module/01-newProject.png">
</p>

<p align="center">
<img src="images/new_module/02-newProjectLocation_v2.png">
</p>

Put as project name the name of the generator with the complete package, which will be:
`ctwedge.generator.<generator-name>`.

Uncheck “use default location”, and click on “Browse” to choose the desired folder:

The default file system will open (in this case Windows File Manager).

<p align="center">
<img src="images/new_module/03-newProjectLocationCreation.png">
</p>

Go to the section with all generators and create a new folder named as the project, i.e. with
package + full name: 
`ctwedge.generator.<generator-name>`.

Select the folder you just created.

Leave the other options unchanged and click next.

<p align="center">
<img src="images/new_module/04-newProjectAddTestFolder_v2.png">
</p>

On the last page, select the "Create new source folder" command to create the "test" folder.  
This will be useful not only for the organization of the project but also for the correct
compilation by Maven.

Once the project has been created, go to the Eclipse package explorer, select it and open
the menu with the right mouse button.

From here you will choose:
* `Configure ⇒ Convert to Plug-in Project`
* `Configure ⇒ Convert to Maven Project options`

This will generate all the necessary structure for both plug-ins and Maven.

<p align="center">
<img src="images/new_module/05-convertTo.png">
</p>

During the conversion to Maven project you will be asked to specify Group Id, Artifact Id,
Version and Packaging.

Enter the following:
- `ctwedge`
- `ctwedge.generator.<generator-name>` (default)
- `1.0.0-SNAPSHOT`
- `jar`

<p align="center">
<img src="images/new_module/06-mavenSetup.png">
</p>

Finally, click on finish.