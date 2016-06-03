
##1. Introduction

The plotting functionality of Jaraviewer is controlled in **plotgenerator.py**; this file uses the plotting functionality from the Jaratoolbox in order to create plots on request to be displayed in a generated HTML.

##2. Functionality

The functionality of **plotgenerator.py** is as follows:

1.First, the back-end calls **plotgenerator.Generate(plot)**, where **plot** represents a single plot request in the form of a dictionary. The fields of the dictionary should be as follows:
    
* 'type' : Contains the requested type of plot as a string. Accepted values are "psychometric", "summary", or "dynamics" 
   
* 'filename' : Contains the filename as the string. The filename should be in the format "mousename_YYYYMMDD_plotType.svg"
    
* 'data': Contains the raw data gained from the loadbehavior.FlexCategBehaviorData(behavFile,readmode='full') function in jaratoolbox

2.The generator then iterates through that list, using the plot type field for each graph to create the requested plot for the data given (using the functions from Jaratoolbox), and saving them to an .svg file saved in the designated IMAGE_PATH directory from the settings file.

3.Once the generator is done, it returns true to show that all plots finished successfully. If the plot uses a name not defined in the naming conventions ("psychometric", "dynamics", or "summary"), the generator returns an error.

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

###Saving a single plot at a time VS looping after all data is loaded to create all plots

Towards the end of the project, it was decided (by Santiago) that it would be safer to create one plot at a time, rather than passing the plotting library a list of plots. This was due to the concern that loading all of the mouse data at once would overload the server computer. After benchmark tests, it was determined that the list of plots did not take up much more memory and that the timing was about the same. However it was decided that choosing to do a single plot at a time would be a safer route for the future.

##4. Notes for the Future

Within the course of this project, we were unable to complete everything we set out to do. However, here are some notes/suggestions to anyone who takes on making improvements to the graphing module in the future:

**Using other plotting libraries**
* Could still be accomplished. Although to replace Jaratoolbox entirely, the entire plotting program would need to be replaced.
* At one point, I suggested an "Advanced plot mode", which would allow the user to plot a single, interactive plot for a set of data. 
** The issue of loading multiple interactive plots was the HTML became almost impossible to load. This mode would circumvent that.

**Resizing plots/ Making plots more readable**
* This would be a fairly easy change to make with the current setup, as there are MatPlotLib functions that could be called to edit the visual parameters of the plot before saving.
* Would need to make sure to call all resizing before each save
* Hardest part would be deciding how the user would determine the size, or , if the computer would resize based on the number of requested plots (which would be much harder to implement).
