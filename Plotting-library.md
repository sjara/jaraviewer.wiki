#Plotting Library

##1. Introduction

The plotting functionality of Jaraviewer is controlled in **plotgenerator.py**; this file uses the plotting functionality from the Jaratoolbox in order to create plots on request to be displayed in a generated HTML.

##2. Functionality

The functionality of **plotgenerator.py** is as follows:
1. First, the back-end calls **plotgenerator.Generate(plots)**, where **plots** is a list of dictionaries and each dictionary contains the data for a single graph. The conventions for each dictionary are as follows:
    
    * 'type' : Contains the requested type of plot as a string. Accepted values are "psychometric", "summary", or "dynamics" 
   
    * 'filename' : Contains the filename as the string. The filename should be in the format "mousename_YYYYMMDD_plotType.svg"
    
    * 'data': Contains the raw data gained from the loadbehavior.FlexCategBehaviorData(behavFile,readmode='full') function in jaratoolbox

2. The generator then iterates through that list, using the plot type field for each graph to create the requested plot for the data given (using the functions from Jaratoolbox), and saving them to an .svg file saved in the designated IMAGE_PATH directory from the settings file.
3. Once the generator is done, it returns true to show that all plots finished successfully. If any plot uses a name not defined in the naming conventions ("psychometric", "dynamics", or "summary"), the generator returns false.

##3. Decisions/Reasoning

Through the process of creating this plot generator, we went through a number of trial and error stages. These decisions were as follows:

###Using Jaratoolbox's Plotting Functions (matplotlib) V.S. Other Libraries

During the early phases of this project, it was requested that we test the functionality of other more interactive options for plots. We tested both Plotly and Bokeh to see if they would work for our purposes; we found that whereas both were very pretty/useful, the interactivity that was desired broke at a certain number of plots per page. Considering the volume of data points per graph, as well as the desire to have around 20+ graphs per page, we decided that either the interactivity would have to be scrapped or we would have to spend more time researching other options. Due to time constraints, it was suggested that the functionality from Jaratoolbox that was already known to work be used for the plotting of our web framework. This was eventually agreed upon, and the plot generator was implemented through the use of the plotting functions within **behavioranalysis.py**. This also helped to simplify the back-end, as the previously mentioned functions take in the raw data directly (allowing us to skip the data processing step). 

**PROS:**
* Simplification of code
* Avoided re-inventing the wheel

**CONS:**
* Harder to upgrade to a different plotting library in the future if desired.
* Runs a bit slow (~5 seconds for 40 plots). Could be fixed with multi-threading/ better loop control
* Plots are not interactive


