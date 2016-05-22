When appropriate, a question may be moved into a Github issue and deleted from here.

## Main structure of the package:
The recommended structure of a Flask project can be found [here](http://exploreflask.readthedocs.io/en/latest/organizing.html). Our structure is below:

    README (general description of the project)
    AUTHORS (list of authors)
    INSTALL (installation instructions)
    jaraviewerapp.py (main script to run)
    settings_EXAMPLE.py (template of settings file)
    doc (folder for documentation)
    templates (folder for html files for frontend)
      |_ index.html (front-end, main user interface)
      |_ plots.html (template for results page with plots)
    static (folder for CSS and icons)
      |_ stylesheet.css
      |_ line.png
    resources (folder for resources such as the source of icons)
      |_ line.svg
      |_ licenses.txt (describing where resources came from and licenses)
    alarm (folder for the alarms module)
      |_ alarm.py (module defining classes for the alarms)
    test (folder for developers to test code)

## Things to do
* How much control should the user have over the layout?
* Graphing returning file paths or just files?
** Graphing module will return SUCCESS boolean and the back-end knows path and file names for plots.
* Should the graphing module keep graphs forever or be able to delete past results?
** Keep them forever, for the moment.
** Also keep the HTML.
** Implement a cron job to delete old plots (after a month).
* How to share HTML with other people? permalink?

## Who does the things to do
* Cron job for deleting files.
* Who is handling the HTML generation?
