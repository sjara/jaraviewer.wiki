<h3>Files import</h3><hr>
* static_plot.html<br>
* dynamic_polt.html<br>
* dynamic_plot.css<br>
* static_plot.css<br>



<h3>How to import the stylesheet from plot html files:</h3>

```html
<link rel="stylesheet" href="jaraviewer/static/dynamic_polt.css"/>
<link rel="stylesheet" href="jaraviewer/static/static_polt.css"/>
```
<h3>Format(static,dynamic)</h3><hr>
* static 
    * The static_plot.html will make the plots by columns, and all the plots will display as a static size, when the plots are outside the view and the user could use the horizontal scroll bar to see them.

<p><strong>code structure:</strong></p>


```html
<h1>date</h1>
<table cellpadding="0" cellspacing="0" border="0">
	
    <tr class="row1">
		<td><h1 style="width:100px;left: 0; top: 2">title 1</h1></td>
		<td><img src="#someimage" /></td>
                <td><img src="#someimage" /></td>
		<td><img src="#someimage" /></td>
		<td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><!--empty space-->
		<td><h1 style="width:100px;left: 0; top: 2">title 2</h1></td>
		<td><img src="#someimage" /></td>
                <td><img src="#someimage" /></td>
		<td><img src="#someimage" /></td>
    </tr>
</table>
```
<p><strong>css structure:</strong></p>

```css
/*add variables here*/
:root{
	--widthX: 600px;
	/*change the width of image here,!!!!!please left the space between "--widthX:" and "300px;", it is import!!!!!!!!!!*/
}
/*layout of break line between each row*/
hr  {
    height: 12px;
    border: 0;
    box-shadow: inset 0 12px 12px -12px rgba(0, 0, 0, 0.5);
}
/*layout of images*/
img  {
	width:var(--widthX);/*change the width here*/
	/*height: 300px*/
}
```
* dynamic
    * The dynamic_plot.html will generate all the plots in dynamic format. I means if the users do not select the columns number, then all the plots will be change their layout automatically when users re-size the window.

<p><strong>code structure:</strong></p>

```html
/*first column*/
<ul class="img_customer"> /*the style will be fix in back_end automatically*/
    <p>title 1</p>
    <li><img src="#someimage"></li>
    <li><img src="#someimage"></li>
    ...
</ul>
/*second column*/
<ul class="img_customer"> /*the style will be fix in back_end automatically*/
    <p>title 1</p>
    <li><img src="#someimage"></li>
    <li><img src="#someimage"></li>
    ...
</ul>

```
<p><strong>css structure:</strong></p>
```css
/*add variables here*/
:root{
	--widthX: 300px;
	/*change the width of image here,!!!!!please left the space between "--widthX:" and "300px;", it is import!!!!!!!!!!*/
} 

/*layout of images from each group*/
ul.img_customer li {
	float: left;
}
/*layout of each column*/
ul.img_customer {
	margin: 0;
	padding: 0;
	white-space: auto;
	overflow-x: auto;
	float: left;
	background-color: #ddd;
}
/*image tag layout*/
img {
	width: var(--widthX);/*please don't change the value from here*/
	height: 280px; /*change the height here*/
}


```