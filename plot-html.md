<h3>Files import</h3><hr>
* static_plot.html<br>
* dynamic_polt.html<br>
* bootstrap.min.css(could be remote import, ex:
```html
<link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css">
```
)
<h3>Format(static,dynamic)</h3><hr>
* static 
    * The static_plot.html will make the plots by columns, and all the plots will display as a static size, when the plots are outside the view and the user could use the horizontal scroll bar to see them.

<p><strong>code structure:</strong></p>


```html
<!-- first row -->
<table cellpadding="0" cellspacing="0" border="0">
	
    <tr class="row1">
                <!-- the first subject -->
		<td><h1 style="width:100px;left: 0; top: 2">mice 1</h1></td> <!-- title -->
		<td><img  style="width:350px" src="./line-chart.png" /></td> <!-- images -->
                <td><img  style="width:350px" src="./line-chart.png" /></td> <!-- images -->
		<td><img  style="width:350px" src="./line-chart.png" /></td> <!-- images -->
                
                <!--empty space for separate the mice-->
		<td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
                
                <!--the second subject-->
		<td><h1 style="width:100px;left: 0; top: 2">mice 2</h1></td>
		<td><img  style="width:350px" src="./line-chart.png" /></td>
        <td><img  style="width:350px" src="./line-chart.png" /></td>
		<td><img  style="width:350px" src="./line-chart.png" /></td>
    </tr>
</table>
```

* dynamic
    * The dynamic_plot.html will generate all the plots in dynamic format. I means if the users do not select the columns number, then all the plots will be change their layout automatically when users re-size the window.

<p><strong>code structure:</strong></p>

```html
<!-- one row -->
<div class="col-lg-12"><h1>2016-4-28</h1></div>
	  <div class="row">
		  <div class="col-lg-6"><!-- first subject -->
		  <div class="page-header">Mouse 1</div><!-- title -->
		  <div class="col-sm-6 col-sm-4"><img class="thumbnail img-responsive" src="./line-chart.png"></a></div><!-- images -->
		  <div class="col-sm-6 col-sm-4"><img class="thumbnail img-responsive" src="./line-chart.png"></a></div><!-- images -->
		  <div class="col-sm-6 col-sm-4"><img class="thumbnail img-responsive" src="./line-chart.png"></a></div><!-- images -->
		  </div>
		  
		  
		  <div class="col-lg-6"><!-- second subject -->
		  <div class="page-header">Mouse 2</div><!-- title -->
		  <div class="col-sm-6 col-sm-4"><img class="thumbnail img-responsive" src="./line-chart.png"></a></div><!-- images -->
		  <div class="col-sm-6 col-sm-4"><img class="thumbnail img-responsive" src="./line-chart.png"></a></div><!-- images -->
		  <div class="col-sm-6 col-sm-4"><img class="thumbnail img-responsive" src="./line-chart.png"></a></div><!-- images -->
		  </div>
</div>
```