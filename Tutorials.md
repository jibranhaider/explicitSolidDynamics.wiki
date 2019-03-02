In order to run a tutorial, navigate to the directory where the tutorial is located. For instance, for the twisting column problem type
```
cd tutorials/twistingColumn
```
Then run the tutorial using the <i>run</i> script provided in the tutorial directory.
```
./run
```
Once the solution is computed, the results can be visualised in ParaView by using the following command
```
paraFoam
```

<br/>

In ParaView, load the nodal displacement field <i>uN</i> under Point Fields in the properties toolbar in order to visualise deformation.

<img src="https://raw.githubusercontent.com/jibranhaider/explicitSolidDynamics/master/docs/postProcessing/pointFields.png" width="35%">

<br/>
<br/>

Now apply the <i>Warp By Vector</i> filter to move the mesh according to the nodal displacements.

<img src="https://raw.githubusercontent.com/jibranhaider/explicitSolidDynamics/master/docs/postProcessing/warpByVector.png" width="35%">

<br/>
<br/>

The VCR controls in ParaView can then be used to visualise the deformation along with cell-wise pressure distribution.

<img src="https://raw.githubusercontent.com/jibranhaider/explicitSolidDynamics/master/docs/gifs/twistingColumn.gif" width="8%">


<br/>
<br/>

If needed, the directory can be cleaned using the <i>clean</i> script in preparation for a fresh simulation.
```
./clean
```