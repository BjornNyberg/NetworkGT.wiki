# Workflow

NetworkGT consists of 5 seperate steps that involve:
1. [**Digitising**](https://github.com/BjornNyberg/NetworkGT/wiki/1.-Digitising-Tools) and correcting an interpretation to produce a topologically consistent fracture network.
2. [**Sampling**](https://github.com/BjornNyberg/NetworkGT/wiki/2.-Sampling-Methods) strategy to analyse a fracture network.
3. [**Geometrical analysis**](https://github.com/BjornNyberg/NetworkGT/wiki/3.-Geometry-Analysis) of a fracture network fracture length distributions, orientations, sets and line frequency. 
4. [**Topological analysis**](https://github.com/BjornNyberg/NetworkGT/wiki/4.-Topology-Analysis) of a fracture networks topology, clusters, blocks and connectivity. 
5. [**Flow assessment**](https://github.com/BjornNyberg/NetworkGT/wiki/5.-Flow-Assessment) of a fracture network including aperture, permeability, percoloation, 1D and 2D flow simulation.

<img src="https://github.com/BjornNyberg/NetworkGT/blob/master/Images/Graphical_Abstract-01.png" width="800">

_NetworkGT workflow from digitising, sampling, geometrical analysis, topological analysis and fluid flow assessment_

***

# Getting Started...
The tutorial will show the basic workflow of NetworkGT. If you require a detailed overview of all the available tools, please view the links available above. A basic introduction to the QGIS is available [here.](https://www.youtube.com/watch?v=NHolzMgaqwE)

## Download Example Dataset

For this example, we will use the Hartland Fracture network dataset available for download [here.](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/G8QQJM) This dataset contains two files, 1) the fracture network delineations that map the fracture lines as individual polylines, and 2) the delineations showing the extent of the observable fractures. 

Once downloaded, drag and drop the contents within the QGIS map. You may be asked to transform the datasets on import, select OK.

## Intital Overview

A good habit in analzing any new dataset is to get an initial overview of the entire study region by analyzing the geometry and topology. To do this we will first explore the geometry of the Hartland Fracture Network:

### Geometry



## Geometrical analysis
## Topological analysis
## Fluid Flow

***
# External Applications
This section contains a list of external scripts or methodology that build on the NetworkGT plugin. We are not the developers of these packages and cannot guarantee that they are updated or work as intended. 

1. [Georef Fracture Traces](https://github.com/ElcoLuijendijk/georef_fracture_traces) - Project 3D fracture networks onto a 2D georeferenced plane for use in NetworkGT.
2. [Fracture Analysis 2D](https://github.com/nialov/fracture-analysis-kit-2d) - Cacluate cross-cutting and abutting relationships from the results obtained by NetworkGT.



