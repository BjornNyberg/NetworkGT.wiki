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

This tutorial is designed to show the main tools and genereal workflow of NetworkGT using a digitized fracture network. 

_It is important to realize that the tutorial does not cover all the available tools (listed above) and does not discuss the theoretical background and considerations that should be used in selecting the different values used in each algorithm. This will hopefully be updated in a future reiteration._

If you require any additional help, please do not hestiate to ask.                         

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
While the steps above helped us to get an understanding of the study region, we may be interested in more detail on spatial distribution of geometrical and topological parameters within a fracture network. This is also an important step towards simulating fluid flow across a fracture network. 

### Contour Grid
1. The [contour grid](https://github.com/BjornNyberg/NetworkGT/wiki/2.-Sampling-Methods) creates an equally spaced rectangular grid for visualization with each grid containing search radius from it centroid point. This search radius is used to create a circular overlapping sampling area to measure the spatial geometrical and topological variability within a fracture network.

To create this grid, use the 'Contour Grid' tool found under the '2. Sampling' toolbox. Use the following options:

    1. Fracture Network or Interpretation Boundary -> Fracture Network
    2. Spacing -> 100
    3. Radius -> 320
    4. Run

This says that each grid will be 100mx100m with a search radius from each centroid of 320m which is 2x the fracture network spacing calculated above.  

_Note - The radius needs to be greater than the grid spacing otherwise there will be no overlap between sampling regions._

_Note2 - We recommend starting with a search radius that is 2x the fracture network spacing although this needs to be adjusted on a case to case basis for artifcats_

2. To prepare the dataset for fluid flow analyses further down in the tutorial, it is wise to calculate the aperture of the fracture lines here before continuing the topological analyses to prevent redoing steps. **Feel free to skip step 2 if fluid flow is not of interest.**

The aperture of the fracture networks is to define the intrinsic permeability and transmisivity in milidarcy's). This information can be defined by the 'Aperture' tool within the '5. Fluid Flow' toolbox that defines the aperature of fractures based on either a scaling relationship to the fracture line lengths or a constant value. _Note that one should also consider the material propoerties of the host rock by adjusting the C coefficenct and the porosity of the fractures._ In this example, we will keep it simple for demonstration purposes and use the default values with the following parameters:

    1. Fracture Network -> Fracture Network
    2. Run

_Important - Use the original fracture network lines considering aperature is calcualted based on a scaling relationship to fracture line length._

3. Next we will recalculate the branches and nodes for the region using the contour grid as our sampling area. Find the 'Branches and Nodes' tool under the 4. Topology toolbox and use the following options:

    1. Network -> Fracture Network
    2. Sample Area -> Grid
    3. Interpretation Boundary -> Interpretation Boundary
    4. Run

4. Rerun the 'Topology Parameters' tool as well using the contour grid as out sampling area. Find the 'Topology Parmeters' tool under the 4. Topology toolbox and use the following options:

    1. Nodes -> Grid Nodes
    2. Branches -> Grid Branches
    3. Sample Areas -> Grid
    4. Run

Now we have a contour grid which displays the spatial distribution of a wide variety of parameters including the number counts of different node and branch types, connections per branch, connections per line, average branch length, average line length, fracture intensity, dimensionless intensity. The initial display shows the connections per branch which is a good indicator for the connectivty of the fracture network (red - high, green - low). For the Hartland Fracture Network, we see that the connectivity is rather poor.


## Fluid Flow

As we have previously established based on the geometrical and topological analyses, the Hartland Fracture network has a poor connectivity. Nonetheless, we will continue to use this example to show the fluid flow workflow concept. 

1.  Considering the aperature was previously calcualted on the fracture network, we can directly calculate the permeability tensor. The permeability tensor is a calulcation of the effective permeability (fracture network plus matrix) within a given sample area. It is used to define Kxx, kxy and kyy to each contour grid prior to use in 2D fluid flow simulations. Find the 'Permeability Tensor' tool in the '5. Fluid Flow' toolbox. Use the following parameters:

     1. Branhces -> Grid Branches
     2. Topology Parameters -> Grid Topology Parameters
     3. Run





***
# External Applications
This section contains a list of external scripts or methodology that build on the NetworkGT plugin. We are not the developers of these packages and cannot guarantee that they are updated or work as intended. 

1. [Georef Fracture Traces](https://github.com/ElcoLuijendijk/georef_fracture_traces) - Project 3D fracture networks onto a 2D georeferenced plane for use in NetworkGT.
2. [Fracture Analysis 2D](https://github.com/nialov/fracture-analysis-kit-2d) - Cacluate cross-cutting and abutting relationships from the results obtained by NetworkGT.


