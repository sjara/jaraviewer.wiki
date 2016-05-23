## Things to include in the developer's documentation

Below are some examples of what should be included in the developer's documentation. This is **not an exhaustive list**, you should add whatever else you think is relevant:
* What files are part of your module?
 * templates/index.html
 * static/stylesheet.css
* What other files does it interact with or depend on?
 * interacts with backend.py, and app.py for front-end testing
* What libraries are used? what is each library used for? (this is what you wrote on Slack)
 * Bootstrap
    * Bootstrap it is a free and open-source front-end library. In addition, Bootstrap has good documentation with examples and demo online, which makes it easier for someone new like me to learn. Moreover, it has a good grid system and most of the HTML elements have already been styled.
 * Google jQuery CDN:
    * Many users already have downloaded jQuery from Google or Microsoft when visiting another site. As a result, it will be loaded from cache when they visit our site, which leads to faster loading time. Also, most CDN's will make sure that once a user requests a file from it, it will be served from the server closest to them, which also leads to faster loading time.
(http://www.w3schools.com/jquery/jquery_get_started.asp)

 * Date Range Picker
    * A JavaScript component for choosing date ranges. Designed to work with the Bootstrap CSS framework. 
      <br>Source: http://www.daterangepicker.com/
* How is the list of subjects stored? (something in javascript or in the back-end?)
 * Stored in subject.txt by back-end
* How are the profiles stored? (something in javascript or in the back-end?)
 * Stored in profile.txt by back-end, and then passed to index.html to generate saved profiles
* How to change the style of a widget from the front-end? (give an example of how to change the color of buttons or something like that, and where to find the appropriate CSS files)
* How to add a new parameter to the front end? (give an example of what would need to change if we want to add a menu for selecting the width of the plots. Describe briefly what would need to change in each file: html, css, backend)
* How to add new data to the profiles? (give an example of how to add a parameter, such as the column number, to the profiles).

Also these questions, but maybe they should be answered by the back-end people:
* Why was Flask chosen?
* What other web frameworks were evaluated? (if none, indicate so).
