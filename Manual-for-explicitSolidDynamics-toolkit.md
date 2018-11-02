
<br/>

Welcome to the wiki page of explicitSolidDynamics toolkit.

## Contents

* [Pre-requisites](#pre-requisites)
* [Installation](#installation)
* [Running tutorials](#running-tutorials)
* [Future work](#future-work)
* [References](#references)
* [FAQ](#faq)




<br/><br/>
<hr>

## Pre-requisites

This toolkit is programmed using C++ and implemented within the object oriented environment of OpenFOAM code. It is compatible with the following OpenFOAM Foundation release versions:
* [OpenFOAM 6](https://openfoam.org/version/6/)
* [OpenFOAM 5](https://openfoam.org/version/5.0/)
* [OpenFOAM 4](https://openfoam.org/version/4.0/)

Once OpenFOAM is downloaded, it is recommended to check that the sample tutorials (provided with the release) work as expected. Prior knowledge of basics of OpenFOAM is recommended to make efficient use of this toolkit, however, it is not mandatory. If someone is interested to learn OpenFOAM then this [blog post](http://jibranhaider.weebly.com/blog/useful-references-for-openfoam-users) might be a good starting point.

Please note that since this toolkit is quite self-contained so it can easily be adapted to previous versions of OpenFOAM.




<br/><br/>
<hr>

## Installation

The toolkit can be obtained by cloning the existing repository.
```
git clone https://github.com/jibranhaider/explicitSolidDynamics
```

The code can then be compiled by using the <i>Allwmake</i> script inside the cloned directory.
```
./Allwmake
```


<br/><br/>
<hr>

## Running tutorials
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




<br/><br/>
<hr>

## Future work

Some of the planned future work includes incorporation of the following features in this toolkit:
* Advanced constitutive models including plasticity and thermo-elasticity.
* Contact scenarios including self-contact.
* Arbitrary element shapes including tetrahedras and polyhedras.





<br/><br/>
<hr>

## References

<ol>
<li>J. Haider, C. H. Lee, A. J. Gil, J. Bonet and A. Huerta. "<i>Development of a high performance parallel computing toolkit for fast solid dynamics in OpenFOAM</i>", Computer Physics Communications. (Submitted)
</li>

<li>J. Haider, C. H. Lee, A. J. Gil, J. Bonet and A. Huerta. "<i>Explicit solid dynamics in OpenFOAM</i>", In proceedings of the 6th ESI OpenFOAM User Conference, Hamburg, Germany, 23-25 October, 2018. &nbsp;
[<a href="https://www.researchgate.net/publication/328697410_Explicit_solid_dynamics_in_OpenFOAM" target="_blank">Download</a>]
</li>

<li>J. Haider. "<i>An upwind cell centred Finite Volume Method for large strain explicit solid dynamics in OpenFOAM</i>", PhD dissertation, Swansea University and Universitat Politècnica de Catalunya, 2018. &nbsp; [<a href="https://www.researchgate.net/publication/327052023_An_upwind_cell_centred_Finite_Volume_Method_for_large_strain_explicit_solid_dynamics_in_OpenFOAM" target="_blank">Download</a>]
</li>
  
<li>
J. Haider, C. H. Lee, A. J. Gil, A . Huerta and J. Bonet. "<i>An upwind cell centred Total Lagrangian finite volume algorithm for nearly incompressible incompressible explicit fast solid dynamic applications</i>", Computer Methods in Applied Mechanics and Engineering, Vol. 340, 684-727, 2018. &nbsp; [<a href="https://www.sciencedirect.com/science/article/pii/S0045782518303086 " target="_blank">Journal</a>] &nbsp; [<a href="https://www.researchgate.net/publication/325825090_An_upwind_cell_centred_Total_Lagrangian_finite_volume_algorithm_for_nearly_incompressible_explicit_fast_solid_dynamic_applications" target="_blank">Download</a>]
</li> 

<li>J. Haider, C. H. Lee, A. J. Gil and J. Bonet. "<i>A first order hyperbolic framework for large strain computational solid dynamics: An upwind cell centred Total Lagrangian scheme</i>", International Journal for Numerical Methods in Engineering, Vol. 109(3), 407-456, 2017. &nbsp;
[<a href="https://onlinelibrary.wiley.com/doi/full/10.1002/nme.5293" target="_blank">Journal</a>] &nbsp;
[<a href="https://www.researchgate.net/publication/302919813_A_first_order_hyperbolic_framework_for_large_strain_computational_solid_dynamics_An_upwind_cell_centred_Total_Lagrangian_scheme" target="_blank">Download</a>]
</li>

<li>J. Haider, C. H. Lee, A. J. Gil, J. Bonet and A. Huerta. "<i>Large strain solid dynamics in OpenFOAM</i>". In proceedings of the 4th ESI OpenFOAM User Conference, Cologne, Germany, 11-13 October, 2016. &nbsp;
[<a href="https://www.researchgate.net/publication/322252036_Large_strain_solid_dynamics_in_OpenFOAM" target="_blank">Download</a>]
</li>

<li>C. H. Lee, A. J. Gil and J. Bonet. "<i>Development of a cell centred upwind finite volume algorithm for a new conservation law formulation in structural dynamics</i>", Computers and Structures, Vol. 118: 13-38, 2013. &nbsp;
[<a href="https://www.sciencedirect.com/science/article/pii/S0045794912003215" target="_blank">Journal</a>] &nbsp;
[<a href="https://www.researchgate.net/profile/Chun_Hean_Lee2/publication/265414699_Lee_Gil_Bonet_CCFVM/links/540e99810cf2df04e756ddb5/Lee-Gil-Bonet-CCFVM.pdf" target="_blank">Download</a>]
</li>  
  
</ol> 




<br/><br/>
<hr>

## FAQ

1. Does this tool-kit support tetrahedral elements?

   `At the moment only hexahedral elements are supported.`



