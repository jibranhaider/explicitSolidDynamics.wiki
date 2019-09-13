The structure of the tutorials directory included in this repository is similar to the official OpenFOAM releases and is shown below:

<img src="https://github.com/jibranhaider/explicitSolidDynamics/blob/master/docs/toolkit/tutorials_structure.png" width="45%">


<br/><br/>

# 1. Pre-processing

### Mesh files:
The tutorials are provided with multiple mesh files identified by a _**.msh**_ extension. These files, generated either using GMSH or ANSYS FLUENT, are named according to the convention below.

`<tutorial_name>_<number_of_cells>.msh`

The user can choose which mesh to use by specifying it in the _**runParameters**_ file located in the _**constant**_ directory.

`meshFile twistingColumn_384.msh;`

### Geometry files:
Additionally, in tutorials where the mesh is generated using GMSH, the GMSH geometry source file (_***.geo**_) is also provided. This gives flexibility to change mesh size according to needs.

### Single/Multi core simulation:
Note that the tutorials in this repository are configured to be executed on a single core. This is specified in the _**decomposeParDict**_ file located in the _**system**_ directory.

`numberOfSubdomains 1;`

Multiple cores could be used for the simulation simply by specifying a higher number for the subdomains. This is accompanied by appropriate inputs for the domain decomposition methodologies offered by OpenFOAM.


<br/>

# 2. Solving

### Run script:
In order to setup and simulate the problem every tutorial is provided with a _**run**_ script. This script will take into account whether a single or multiple core simulation is requested, convert mesh to OpenFOAM format and generate initial conditions if needed. The script can be executed by typing the following inside the tutorial directory.
```
./run
```

### Log file:
The solver output is directed to the log file written as

`log.<solver_name>`

The solver output is also displayed on the terminal screen for a single core run. However, in the case of a parallel run, the solver runs in the background. Therefore, to see the solver output on the fly type
```
tail -f log.<solver_name>
```


<br/>

# 3. Post-processing

### ParaFoam script:
OpenFOAM comes with the _**paraFoam**_ script that launches _**ParaView**_ for post-processing. This script can be executed as
```
paraFoam
```
Note that in the case of a parallel simulation, the results need to be reconstructed before to allow visualization of the whole domain. This can be done as
```
reconstructPar -withZero
```
### Move mesh:
In ParaView, load the nodal displacement field _**uN**_ (or _**u**_ in the case of vertex-centred code) under Point Fields in the properties toolbar.

<img src="https://raw.githubusercontent.com/jibranhaider/explicitSolidDynamics/master/docs/postProcessing/pointFields.png" width="35%">

<br/>
<br/>

Now apply the <i>Warp By Vector</i> filter to move the mesh according to the nodal displacements.

<img src="https://raw.githubusercontent.com/jibranhaider/explicitSolidDynamics/master/docs/postProcessing/warpByVector.png" width="35%">

### Visualisation:
The VCR controls in ParaView can then be used to visualise the deformation along with cell-wise (or node-wise for vertex-centred code) pressure distribution.

<img src="https://raw.githubusercontent.com/jibranhaider/explicitSolidDynamics/master/docs/gifs/twistingColumn.gif" width="8%">

### Clean case:
All tutorials are provided with a _**clean**_ script which deletes the output of a previous run in preparation for a fresh simulation and can be executed as follows
```
./clean
```