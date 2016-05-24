# Things to include in the developer's documentation

Below are some examples of what should be included in the developer's documentation. This is **not an exhaustive list**, you should add whatever else you think is relevant:
## What files are part of your module? (Front-End Files)
 * templates/index.html
 * static/stylesheet.css

## What other files does it interact with or depend on? (Front-End Files' Dependencies)
 * Interacts with backend.py, backend_extend.py, and app.py for front-end testing

## What libraries are used? what is each library used for? (this is what you wrote on Slack)
 * Bootstrap
    * Bootstrap it is a free and open-source front-end library. In addition, Bootstrap has good documentation with examples and demo online, which makes it easier for someone new like me to learn. Moreover, it has a good grid system and most of the HTML elements have already been styled.
 * Google jQuery CDN:
    * Many users already have downloaded jQuery from Google or Microsoft when visiting another site. As a result, it will be loaded from cache when they visit our site, which leads to faster loading time. Also, most CDN's will make sure that once a user requests a file from it, it will be served from the server closest to them, which also leads to faster loading time.
(http://www.w3schools.com/jquery/jquery_get_started.asp)

 * Date Range Picker
    * A JavaScript component for choosing date ranges. Designed to work with the Bootstrap CSS framework. 
      <br>Source: http://www.daterangepicker.com/


## How is the list of subjects stored? (something in javascript or in the back-end?)
 * Stored in subject.txt by back-end


## How are the profiles stored? (something in javascript or in the back-end?)
 * Stored in profile.txt by back-end, and then passed to index.html to generate saved profiles


## How to change the style of a widget from the front-end? 
(give an example of how to change the color of buttons or something like that, and where to find the appropriate CSS files)

###Plot Types:
####How to change image --> in templates/index.html

``` html
<div class="form-group">
    <label class="control-label col-sm-2">Plot Type:</label> 
    <div class="col-sm-6">
            
        <input type="checkbox" id="psychometric" value="psychometric" name="plotType" class="hidden_plot">
        <label class="label_item" for="psychometric">
            <img src="static/img/line.png">
            <div class="label_name">Psychometric</div>    
        </label>
        
        <input type="checkbox" id="summary" value="summary" name="plotType" class="hidden_plot">
        <label class="label_item" for="summary">
            <img src="static/img/bar.png">
            <div class="label_name">Summary</div>
        </label>
        
        <input type="checkbox" id="dynamics" value="dynamics" name="plotType" class="hidden_plot">
        <label class="label_item" for="dynamics">
            <img src="static/img/stats.png">
            <div class="label_name">Dynamics</div>
        </label>
    </div>
</div>
```

Add images to static/img folder, and identify new file path ``<img src="static/img/newfile.png"> ``.

####How to change selected border color, thickness, style  --> static/css/stylesheet.css

``` css
.hidden_plot:checked + label {
    border: 2px inset #ff3333; 
    opacity: .9;
}
```

Color: "#ff3333" replace with any other color. 
More color options can be found with [HTML Color Picker](http://www.w3schools.com/colors/colors_picker.asp).

Border thickness: "2px" adjust according to fit situation

Border style: "inset" can pick other border style.
More [CSS borders](http://www.w3schools.com/css/css_border.asp) options.





## How to add a new parameter to the front end? 
(give an example of what would need to change if we want to add a menu for selecting the width of the plots. Describe briefly what would need to change in each file: html, css, backend)


## How to add new data to the profiles? 
(give an example of how to add a parameter, such as the column number, to the profiles).