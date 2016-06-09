#Developer's documentation

## What files are part of your module?
 * templates/index.html
 * static/stylesheet.css


## What other files does it interact with or depend on? (File's Dependencies)
 * jaraviewerapp.py interacts with backend.py 
 * front-end testing uses ~/test/Flask/app.py


## What libraries are used? what is each library used for? (this is what you wrote on Slack)
####Bootstrap
Bootstrap it is a free and open-source front-end library. In addition, Bootstrap has good documentation with examples and demo online, which makes it easier for someone new like me to learn. Moreover, it has a good grid system and most of the HTML elements have already been styled.
<br>[Bootstrap Overview](http://getbootstrap.com/getting-started/)
<br>[Bootstrap Component](http://getbootstrap.com/components/)

####Google jQuery CDN:
Many users already have downloaded jQuery from Google or Microsoft when visiting another site. As a result, it will be loaded from cache when they visit our site, which leads to faster loading time. Also, most CDN's will make sure that once a user requests a file from it, it will be served from the server closest to them, which also leads to faster loading time.
(http://www.w3schools.com/jquery/jquery_get_started.asp)

jQuery is a Javascript library that allows us to write Javascripts inside HTML files. "jQuery takes a lot of common tasks that require many lines of JavaScript code to accomplish, and wraps them into methods that you can call with a single line of code. jQuery also simplifies a lot of the complicated things from JavaScript, like AJAX calls and DOM manipulation."
<br>More information can be found [here](http://www.w3schools.com/jquery/jquery_intro.asp)



####Date Range Picker
A JavaScript component for choosing date ranges. Designed to work with the Bootstrap CSS framework. Can easily display two calendars.
<br>Source: http://www.daterangepicker.com/


## How is the list of subjects stored?
Stored in subject.txt by back-end. 


## How are the profiles stored? (something in javascript or in the back-end?)
Stored in profile.txt by back-end, and then passed to index.html to generate saved profiles
In addition, saved profiles are displayed with profileClickHandler() function in jQuery. (Source file in templates/index.html)


## How to change the style of a widget from the front-end? 
(give an example of how to change the color of buttons or something like that, and where to find the appropriate CSS files)

### Subjects:

#### How to change button color:
Subjects Buttons are dynamically created in backend.py, and passed as a variable in jaraviewerapp.py to index.html
In order to modify button style, locate backend.py, and edit input class.

This is the function that generates subject buttons. (You may notice that they are actually input type checkbox. They look like regular buttons, however they function like checkboxes to allow users to select on more than subjects.)
``` python
def format_index(mic):
    mouse_str = ""
    count = 1
    is_break = ""
    for mouse in mic:
        if count%4 == 0:
            is_break = "<br>"
        mouse_str += "<input type ='checkbox' id='{sub}' name='subject' value='{subj1}' class='hidden_subject'>	<label class='label_subject btn btn-primary' for='{sub2}'>	<div class='label_name'>{subj2}</div>	</label> {is_bre}".format(sub=mouse,subj1=mouse,sub2=mouse,subj2=mouse,is_bre=is_break)
        count += 1
        is_break = ""
    return mouse_str

```

The button is displayed as a button using Bootstraps custom button styles. <br> 
Simply change the label class to modify the button color. `<label class='label_subject btn btn-primary'>` <br>
More Bootstrap button classes can be found [here](http://v4-alpha.getbootstrap.com/components/buttons/).

####

###Plot Types:
####How to change image?
Locate in templates/index.html

``` html
<div class="form-group">
    <label class="control-label col-sm-2">Plot Type:</label> 
    <div class="col-sm-6">
            
        <input type="checkbox" id="psychometric" value="psychometric" name="plotType" class="hidden_plot">
        <label class="label_item" for="psychometric">
            <img src="static/line.png">
            <div class="label_name">Psychometric</div>    
        </label>
        
        <input type="checkbox" id="summary" value="summary" name="plotType" class="hidden_plot">
        <label class="label_item" for="summary">
            <img src="static/bar.png">
            <div class="label_name">Summary</div>
        </label>
        
        <input type="checkbox" id="dynamics" value="dynamics" name="plotType" class="hidden_plot">
        <label class="label_item" for="dynamics">
            <img src="static/stats.png">
            <div class="label_name">Dynamics</div>
        </label>
    </div>
</div>
```

Add images to static folder, and identify new file path ``<img src="static/newfile.png"> ``.
Images are currently in PNG format size 32x32. 


####How to change selected border color, thickness, style  --> static/css/stylesheet.css

``` css
.hidden_plot:checked + label {
    border: 2px inset #ff3333; 
    opacity: .9;
}
```

Color: "#ff3333" replace with any other color. More color options can be found with [HTML Color Picker](http://www.w3schools.com/colors/colors_picker.asp). <br>

Border thickness: "2px" adjust according to fit situation <br>

Border style: "inset" can pick other border style. More [CSS borders](http://www.w3schools.com/css/css_border.asp) options.


## Checks if plot types or subjects are selected
The valthisform() functions checks if any subject or plot type checkboxes are selected. 
For instance, if no subject checkbox is selected, then it will change the attribute format to require, which requires user to select at least one checkbox in order to proceed. If the user attempts to proceed without selecting a subject checkbox, then he or she will see a pop up screen telling them to please select one subject. Then the user can close the pop up screen and select a subject checkbox and move on to the next step or submitting the request if all fields are selected properly. Vice versa for the plot type checkboxes, it will require user to select at least one plot type in order to submit the request. 

``` javascript
function valthisform(){
                    
     // catching subject checkboxes
     if( $("[name='subject']:checked").length == 0){
     	alert("Please select a subject.");
     	$("[name='subject']").attr("required", "required");
     } else {
     	$("[name=subject]").removeAttr("required");
     }

     // catching plottype checkboxes
     if( $("[name='plotType']:checked").length == 0){
     	alert("Please select a plot type.");
     	$("[name='plotType']").attr("required", "required");
     	
     } else {
     	$("[name=plotType]").removeAttr("required");
     }
}
````


## How to add a new parameter to the front end? 
(give an example of what would need to change if we want to add a menu for selecting the width of the plots. Describe briefly what would need to change in each file: html, css, backend)

Example: Selecting Width of Plots

```html
<div class="form-group">
    <label class="control-label col-sm-2" for="width-num">Plot Width:</label>    
        <div class="col-sm-6">
            <select class="form-control" id="width-num" name="widthNum" required>
                <option value="" selected disabled>Select Width Size</option>
                <option value="-">-</option>
                <option value="1">1</option>
                <option value="2">2</option>
                <option value="3">3</option>
        </select>
    </div>
</div>
```
The code example above can be be used to add a new select tag for selecting plot width. Add this code to the index.html file to where you want it to be. It can be below or above other `<div class="form-group">`.

This information will be send through POST when user submit form. And can be retrieved on jaraviewerapp.py in the execute function with `width = str(request.form['widthNum'])`


## How to add new data to the profiles? 
(give an example of how to add a parameter, such as the column number, to the profiles).

Handle by jaraviewerapp.py and backend.py. Front end, only displays saved profile data. 
Edit front-end display by:

Add select option in profileClickHandler() javascript function. 
```javascript

// data range option
$("[name='dateRange']").val(data.dateRange);

// column number
$("#column-num option[value="+data.columNum +"]").prop("selected", true);

```

## Here are the things that we did not had time to complete
* Issue #38 and #7 

## Debug
####Possible options but not limited to the following:
1. Create a small app.py to run only the front-end pages that you would like to test.
2. Run jaraviewerapp.py, debug with browser developer tool.

Developer Tools Documentations
* [Google Chrome](https://developer.chrome.com/devtools)
* [Firefox](https://developer.mozilla.org/en-US/docs/Tools)
* [Safari](https://developer.apple.com/library/iad/documentation/AppleApplications/Conceptual/Safari_Developer_Guide/GettingStarted/GettingStarted.html)