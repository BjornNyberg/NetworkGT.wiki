## Installation

1. Please **download and install** an appropriate **QGIS** version from the main website [here.](https://qgis.org/)
2. If you wish to use 1D flow simulations then **download and install** an appropriate **Gmsh** version [here.](http://gmsh.info/) Gmsh is used by PorePy to define the mesh of a fracture network.
3. **Install NetworkGT via the Plugin Manager.** Plugins -> Manage and Install Plugins... -> search "NetworkGT" -> Install Plugin. 
4. **Activate the Processing Toolbox. **View -> Panels -> Processing Toolbox Panel. 

## Windows
5. If you have admin rights, then exit QGIS and open QGIS application again by right-clicking and select "Run as administrator".
6. Find NetworkGT in the Processing Toolbox Panel and select **NetworkGT -> Configure -> Configure NetworkGT**
7. A pop-up window will be displayed warning the user that python modules will be installed. **Select 'Yes'**
8. A second pop-up window will ask if Gmsh should be configured. If Gmsh was downloaded in step 2., **select 'Yes' and find the gmsh.exe file.**
9. NetworkGT is now installed!

## Mac OS or Manual
5. **Install the necessary python modules manually.** See the official Python instructions [here.](https://packaging.python.org/tutorials/installing-packages/)

Please install the following dependencies: 
***
* 'networkx'
* 'numpy'
* 'scipy'
* 'scikit-image'
* 'cython'
* 'pandas==0.25.1'
* 'plotly==3.3.0' 
* 'meshio == 2.3.8'
***
6. Find NetworkGT in the Processing Toolbox Panel and select **NetworkGT -> Configure -> Configure NetworkGT**
7. A pop-up window will be displayed warning the user that python modules will be installed. **Select 'No'**
8. A second pop-up window will ask if Gmsh should be configured. If Gmsh was downloaded in step 2., **select 'Yes' and find the gmsh.exe or gmsh.dmg file.**
9. NetworkGT is now installed!