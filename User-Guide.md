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
The tutorial will show the basic workflow of NetworkGT. It does not cover all the available tools which are described in detail above. A basic introduction to the QGIS is available [here.](https://www.youtube.com/watch?v=NHolzMgaqwE) If you require any additional help, please do not hestiate to ask.                         

## Download Example Dataset

For this example, we will use the Hartland Fracture network dataset available for download [here.](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/G8QQJM) This dataset contains two files, 1) the fracture network delineations that map the fracture lines as individual polylines, and 2) the delineations showing the extent of the observable fractures. 

Once downloaded, drag and drop the contents within the QGIS map. You may be asked to transform the datasets on import, select OK.

## Intital Overview

A good habit in analzing any new dataset is to get an initial overview of the entire study region by analyzing the geometry and topology. To do this we will first explore the geometry of the Hartland Fracture Network:

### Geometry

1. The first logical geometrical parameter to analyze is the distribution analysis. This plots the cumulative line frequency against fracture length using different size distributions (e.g., negative exponential, power-law, normal, log-normal). Open the 'Distribution Analysis' tool found within the 3. Geometry toolbox and use the default settings:

    1. Click Run (lower right hand corner)

In the Hartland Fracture Network, we observe a power-law distribution in the size of fractures.

_Please note that these figures are interactive and may be downloaded in a number of different formats for post-editing._

2. Another important parameter to analyze is the Rose Diagram that may provide further insightful information to classify sets of different fracture lines. In this example, open the 'Rose Diagram' tool found within the 3. Geometry toolbox and select the following options:

    1. Equal Area -> checked
    2. Percentage -> checked
    3. Run

In this initial overview, we can perhaps deduce that the Hartland Fracture Network has at least two sets with the main set occuring in the 145 degree bin. 

3. To prepare for our contour grid analyses below, we will look at the 'Line Frequency' plots. The line frequency is a cumulative measure of how frequently a fracture line intersects a sample line. The first step in creating a line frequency plot is to create a line grid to sample against the Hartland Fracture Network. To achieve this, open the 'Line Grid' tool found within the 2. Sampling toolbox and select the following options:

    1. Spacing -> 500
    2. Rotation -> 55

This will create a series of lines at a 55 degree angle at a 500m spacing. The 55 degree angle was chosen considering it is perpendicular to the 145 degree bin observed from the rose diagram plot.

4. Next we will plot the actual fracture frequency along those grid lines by using the 'Line Frequency' tool found within the 3. Geometry toolbox. Use the following parameters:

    1. Line Grid -> Line Grid
    2. Fracture Network -> Fracture Network
    3. Combine Plots -> Checked
    4. Run

This will create one line frequency plot at each line. Note that sample #4 running through the center of the map has a mean spacing of roughly 160meters. 

### Topology

5. The topology of a fracture network shows information about the arrangment of fractures within a network and its connectivity. To create this information, we first need to split the dataset into a series of branches and nodes. This is achived by the 'Branches and Nodes' tool found within the 4. Topology toolbox. Use the following options:

    1. Network -> Fracture Network
    2. Sample Area -> Interpretation Boundary
    3. Interpretation Boundary -> Interpretation Boundary
    4. Run

The sample area lets the algorithm know which area to analyze. The interpretation boundary shows the maximum observable extent of mapped fractures which is important in order to statistically account for the unknown information outside that region.

6. Once the branches and nodes have been created, we can analyze the statistics and plot the information on ternary plots using the 'Topology Parameters' tool found within the 4. Topology toolbox. Use the following options:

    1. Nodes -> Nodes
    2. Branches -> Branches
    3. Sample Areas -> Interpretation Boundary
    4. Plot -> Checked

Great now we have an initial topological analysis of the Hartland Fracture Network with statistics available in the attribute table of the new vector layer. An initial view of the ternary plots show that the connectivity of the fracture network is rather low (~1 connections/branch). We would expect a fracture network to be fully connected at roughly 1.56. 

## Spatial Analysis


### Contour Grid

***
# External Applications
This section contains a list of external scripts or methodology that build on the NetworkGT plugin. We are not the developers of these packages and cannot guarantee that they are updated or work as intended. 

1. [Georef Fracture Traces](https://github.com/ElcoLuijendijk/georef_fracture_traces) - Project 3D fracture networks onto a 2D georeferenced plane for use in NetworkGT.
2. [Fracture Analysis 2D](https://github.com/nialov/fracture-analysis-kit-2d) - Cacluate cross-cutting and abutting relationships from the results obtained by NetworkGT.


