When appropriate, a question may be moved into a Github issue and deleted from here.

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
