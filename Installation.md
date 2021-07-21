<img src="https://github.com/BjornNyberg/NetworkGT/blob/master/Images/NetworkGT_Logo1.png" width="500">

## Installation

1. **Download and install QGIS**  from the official [website.](https://qgis.org/)
2. If you wish to use 1D flow simulations, **download and install Gmsh** available [here.](http://gmsh.info/)
3. **Run the QGIS application.** If you have admin access, right-click -> "Run as administrator".
4. **Install NetworkGT via the Plugin Manager.** Plugins -> Manage and Install Plugins... -> search "NetworkGT" -> Install Plugin. 
5. **Activate the Processing Toolbox.** View -> Panels -> Processing Toolbox Panel. 

## Windows
6. Find NetworkGT in the Processing Toolbox Panel and select **NetworkGT -> Configure -> Configure NetworkGT**
7. A pop-up window will be displayed warning the user that python modules will be installed. **Select 'Yes'**
8. A second pop-up window will ask if Gmsh should be configured. If Gmsh was downloaded in step 2., **select 'Yes' and find the gmsh.exe file.**
9. A third pop-up window will ask if Plotly Studio should be configured. If interactive plots are desired, sign up for a free Plotly Studio account and generate a username and API key [here.](https://chart-studio.plotly.com/settings/api#/). Select 'Yes' and enter the username and API key above. 
10. NetworkGT is now installed!

## Mac OS or Manual
6. **Install the necessary python modules manually.** See the official Python instructions [here](https://packaging.python.org/tutorials/installing-packages/)

Please install the following dependencies: 
***
* 'networkx'
* 'numpy'
* 'scipy'
* 'scikit-image'
* 'cython'
* 'sympy'
* 'pandas==0.25.1'
* 'plotly==4.12.0' 
* 'meshio == 2.3.8'
***
7. Find NetworkGT in the Processing Toolbox Panel and select **NetworkGT -> Configure -> Configure NetworkGT**
8. A pop-up window will ask if Gmsh should be configured. If Gmsh was downloaded in step 2., **select 'Yes' and find the gmsh.exe or gmsh.app file.**
9. A third pop-up window will ask if Plotly Studio should be configured. If interactive plots are desired, sign up for a free Plotly Studio account and generate a username and API key [here](https://chart-studio.plotly.com/settings/api#/). Select 'Yes' and enter the username and API key above. 
10. NetworkGT is now installed!