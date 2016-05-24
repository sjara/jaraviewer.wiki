## Things to include in the developer's documentation

Below are some examples of what should be included in the developer's documentation. This is **not an exhaustive list**, you should add whatever else you think is relevant:
* What does your module depend on? what is each library or module used for?
* What files are part of your module and what does each one of them do?
* How is the module structured (in general)? briefly, what does each class/method do?
* What data does your module save? where does it save it? in what format?
* In what format this module receives information from the front-end?
* In what format this module sends information to the plotting library?
* What would one need to change in this module when a new parameter is added to the front-end? (give an example of what would need to change if we want to add a parameter for selecting the width of the plots. Describe briefly what would need to change in each file.)
* Why Flask? what other frameworks were evaluated? (if none, please indicate so)
* How to change the default size of the plots