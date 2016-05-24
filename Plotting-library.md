```FIXME: Fix formatting of this page```

```FIXME: Describe the final choice, what it does, what parameters it needs, and who defines where things are saved```

How should we generate the plots?
* One idea is to generate SVG or PNG plots in Python (using jaratoolbox), save them to disk and load them on request.
* Another idea is to use a javascript plotting library (such as D3.js) to render them directly on the webpage. See a list http://www.sitepoint.com/15-best-javascript-charting-libraries/
* Last, there are tools that allow generating the plots online and linking to them. See for example the [issue about Plotly](/sjara/jaraviewer/issues/2).

Graph Generation, Notes/Recommendation (May 3, 2016)
By: James Vargas-Witherell


Plotting Frameworks:

Bokeh: 

Pros: 
-	Fast HTML generation 
-	Interactive plots
-	Can handle multiple plots up to a limit (see ‘testBokeh.py’ for an example of generation)

Cons: 
-	Can’t handle the number of plots requested 
o	Can handle up to about 5 with smaller data sets
-	Has some issues with generation requiring different variable names (once again, see code)

Plotly:

Pros: 
-	Very pretty plots, 
-	Allows for direct data comparison, 
-	MatPlotLib conversion built-in
o	see: https://plot.ly/python/matplotlib-to-plotly-tutorial/ 

Cons:
-	Offline mode is the only way to save plots locally
o	To use unlimited online(private) storage a license would need to be purchased
-	Much slower than other two options
-	Subplots (may?) not support multiple types + way harder to implement than bokeh

MatPlotLib/PyPlot:

Pros: 
-	Can handle multiple plots on a page, 
-	code already has a start from previous software (faster to implement), 
-	we already know it works.

Cons: 
-	Plots are simplistic 
o	Not interactive 
-	Wouldn’t be much work to re-use code from the previous program to make the new one (not sure if this is an issue or not)

Recommendation:

My recommendation would be twofold:
-	Stick with MatPlotLib for the time being in order to generate multiple plots per page
o	Simple to recode
♣	Hardest part would be dynamically creating HTML, but that isn’t even that difficult
o	We know it can do everything we want
o	Could have a working module in less than a week
-	Look into a “Advanced Plot” mode
o	Would allow the user to create a single, interactive plot
♣	Limited options
♣	Useful for getting into the nitty-gritty of a single set of data
o	Would use one of the more powerful engines for this (Bokeh or Plotly)
o	Allow the user to download that plot as a separate file as well for comparison sake.
o	Second mode would be easy enough to create once the multi-plot mode is done, as with using the simpler framework the first module would be created fairly rapidly.
