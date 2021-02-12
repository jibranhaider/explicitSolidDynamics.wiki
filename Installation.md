The toolkit is programmed using C++ and implemented within the object oriented environment of OpenFOAM code. The major releases of the cell-centred toolkit are compatible with OpenFOAM Foundation releases ([v6](https://openfoam.org/version/6/), [v5](https://openfoam.org/version/5.0/), [v4](https://openfoam.org/version/4.0/)) and are listed as follows:
* [Version-2.0.0](https://github.com/jibranhaider/explicitSolidDynamics/releases/tag/2.0.0)
* [Version-1.0.0](https://github.com/jibranhaider/explicitSolidDynamics/releases/tag/1.0.0)

Currently the cell-centred repository is only compatible with the latest OpenFOAM Foundation release ([v7](https://openfoam.org/release/7/)). The vertex-centred toolkit supports OpenFOAM Foundation releases ([v7](https://openfoam.org/release/7/), [v6](https://openfoam.org/version/6/), [v5](https://openfoam.org/version/5.0/), [v4](https://openfoam.org/version/4.0/)). Note that both toolkits can easily be adapted to previous versions of OpenFOAM.


Once OpenFOAM is downloaded, it is recommended to check that the sample tutorials (provided with the release) work as expected. Prior knowledge of basics of OpenFOAM is recommended, however, it is not mandatory. If someone is interested to learn OpenFOAM then this [blog post](https://jibranhaider.com/blog/references-for-openfoam-users-and-developers/) might be a good starting point.

The cell-centred toolkit can be obtained by cloning the existing repository.
```
git clone https://github.com/jibranhaider/explicitSolidDynamics
```
For vertex-centred alternative use the following.
```
git clone https://github.com/jibranhaider/explicitSolidDynamics_vc
```

Both codes can then be compiled by using the <i>Allwmake</i> script inside the cloned directory.
```
./Allwmake
```
