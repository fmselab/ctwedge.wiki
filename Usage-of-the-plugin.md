# CTWedge Eclipse Plugin usage
### Combinatorial Testing Web EDitor and GEnerator
<p align="center">
<img src="https://raw.githubusercontent.com/fmselab/ctwedge/master/ctwedge.parent/ctwedge.web/WebRoot/logo.png" width="200" alt="CTWedge logo">
</p>


This page provides a user guide to the usage of the Eclipse Plugin of [CTWedge](https://github.com/fmselab/ctwedge).

1. First, install it, following the instructions in the [home page](https://github.com/fmselab/ctwedge).
2. Create any empty project (or use an existing one), then press `New` -> `Other...`, and choose `New CTWedge File Wizard`. Complete the wizard entering the filename and the project into which create the CTWedge model file (with the extension `.ctw`).

<p align="center">
<img src="images/usage/newFile0.png" width="350" alt="Create New File 0">
</p>
<p align="center">
<img src="images/usage/newFile1.png" width="350" alt="Create New File 1">
</p>
<p align="center">
<img src="images/usage/newFile2.png" width="350" alt="Create New File 2">
</p>

3. Once written the model, to run CTWedge, right click on the file and press `Run As` -> `Run Configurations...`

<p align="center">
<img src="images/usage/runConfigurations.png" width="400" alt="Run Configurations">
</p>

4. Create a new CTWedge configuration (if not already present), set the configurations wished, and press `Apply` and `Run`

<p align="center">
<img src="images/usage/settings.png" width="350" alt="Settings">
</p>
<p align="center">
<img src="images/usage/generatedTS.png" width="350" alt="Run As">
</p>

5. The generated Test Suite can be exported, as Excel file or CSV, specifying the location.

<p align="center">
<img src="images/usage/export.png" width="350" alt="Export" />
</p>

### Possible Issues
- If a view with the generated test suite does not appear, or an error is shown, perform the previous three steps again, in the order above. Note: if you right click and press `Run As` -> `CTWedge`, it works *only* if a run configuration already exists (step 1 above has been performed previously), and it re-executes that configuration.

<p align="center">
<img src="images/usage/runas.png" width="350" alt="Run As" />
</p>

- If a popup window with a `NULL` error shows up, please make sure to have Xtext installed in Eclipse.

For other problems, please contact [Marco Radavelli](mailto:marco.radavelli@unibg.it)

Last Update 21.05.2019
