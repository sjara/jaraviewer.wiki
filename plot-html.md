<h3>Files import</h3><hr>
static_plot.html
dynamic_polt.html
bootstrap.min.css
<h3>Format(static,dynamic)</h3><hr>
* static 
    * The static_plot.html will make the plots by columns, and all the plots will display as a static size, when the plots are outside the view and the user could use the horizontal scroll bar to see them.

<p>code layout:</p>


```html
<!-- first row -->
<table cellpadding="0" cellspacing="0" border="0">
	
    <tr class="row1">
                <!-- the first mice -->
		<td><h1 style="width:100px;left: 0; top: 2">mice 1</h1></td> <!-- title -->
		<td><img  style="width:350px" src="./line-chart.png" /></td> <!-- images -->
                <td><img  style="width:350px" src="./line-chart.png" /></td> <!-- images -->
		<td><img  style="width:350px" src="./line-chart.png" /></td> <!-- images -->
                
                <!--empty space for separate the mice-->
		<td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
                
                <!--the second mice-->
		<td><h1 style="width:100px;left: 0; top: 2">mice 2</h1></td>
		<td><img  style="width:350px" src="./line-chart.png" /></td>
        <td><img  style="width:350px" src="./line-chart.png" /></td>
		<td><img  style="width:350px" src="./line-chart.png" /></td>
    </tr>
</table>
```

* dynamic
    * The dynamic_plot.html will generate all the plots in dynamic format. I means if the users do not select the columns number, then all the plots will be change their layout automatically when users re-size the window.