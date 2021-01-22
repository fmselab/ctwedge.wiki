## Dependencies and plug-in definition

The new generator was successfully created. Now the dependencies need to be added and
the plug-in to be defined.

To do this, open the MANIFEST.MF file created during the conversion to plugin project: this
will be shown by Eclipse in a custom editor.

Scroll through the tabs at the bottom of the screen until you find the one called
"Dependencies". There you can enter the "required plug-ins" and "imported packages".

As required plug-ins add:
- `ctwedge` (basic plugin with grammar)
- `ctewdge.util` (plug-in with all support classes)
- `org.eclipse.emf.ecore` (plug-in needed to build the instance of the generator class
while using it from the benchmark class)

As imported packages add:
- `org.junit` (for testing with junit4)


Obviously import all other generator-specific dependencies.

<p align="center">
<img src="images/new_module/07-dependencies.png">
</p>

At this point the generator class can be created. This must be done through the Eclipse
project explorer menu, adding a new package to the “src” folder and then creating a new
class inside that package.

The package name is the same as always: 
`ctwedge.generator.<generator-name>`

<p align="center">
<img src="images/new_module/08-class_v2.jpg">
</p>

The generator will have to extend the ICTWedgeTestGenerator superclass.   
ICTWedgeTestGenerator forces to extend the getTestSuite() method: it takes as input a
model in the form of a CitModel object and returns a TestSuite object, whose constructor
must receive:
- the CitModel
- a string in csv format with:
  * first line: list of parameter names
  * following lines: parameter values for each test generated

It will be up to the class to translate the input model from the ctw format (contained in the
CitModel object) to the specific language of the generator.

The benchmark framework forces to calculate the execution time of the executable that  produces the output. This value will be saved in a variable of  the returned `TestSuite` object.

This is calculated by finding the start and end time with the `Sysytem.currentTimeMillis()`function, and then make the difference between the two values to find the numberof milliseconds elapsed.

The next step is to define the extension point.
To do this, go to the Eclipse editor of the plugin.xml file, in the "Extension" section. At that point add a new extension of type `ctwedge.util.ctwedgeGenerators`, right click on that and
select `add a new generator`.

The options to set for the plug-in are as follows:

<p align="center">
<img src="images/new_module/09-extensionDetail.png">
</p>

Of which GeneratorPrototype accepts a Java class, so it can be chosen using the Browse button by opening the following interface:

<p align="center">
<img src="images/new_module/10-extensionSelect.png">
</p>

The other parameters are strings.
After these steps, the instance of the class that extends the `ICTWedgeTestGenerator` interface will
be seen by the benchmark class, which can be launched as Junit Plug-In Test.