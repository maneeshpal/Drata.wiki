overview

### Drata is a simple data visualization tool built with primary focus on data segmentation.

how it works ?

Drata is a self hosted software that can be deployed in your local network. It connects to your existing database(s) and provides you the tools for analyzing your data without any limitations. Well, that might be a little strong claim, but Drata is schema agnostic, and relies on the user to determine the validity of data queries.
Drata currently supports Mongodb and MS Sql Server. More integrations are being actively developed.
Drata is a single page app, that runs on Node, and the visualizations are powered by D3 js. It currently supports a light theme and dark theme. 

Dashboards & widgets:

There is no limit to the number of dashboards you can have. Dashboard can host multiple widgets. Each dashboard can be tagged with an identifier, which essentially lets you organize your dashboards into groups. It is n - n relation between tags and dashboards. So, you may attach a dashboard to multiple tags and have each tag reference multiple dashboards. 

Each widget can be connected to a collection/table in a different data source, giving you the ability to draw analytics from different datasources on any given dashboard. A widget can be placed anywhere on a dashboard and is completely responsive. There are 24 different combination of width and height allowed for a widget. So, every dashboard can be unique in style. Widgets are cloneable, and you can have as many copies of the same widget as you want on different dashboards.

The datasources should be set in config.json under /routes. You may have as many instances of Mongodb or Ms Sql server as you want. ‘Alias’ property should be unique to properly identify the datasource.



Segmentation:
Drata provides an elegant way to slice/dice and group your data. The way aggregations are done very closely resembles the way you would use aggregations on a sql query. There are 3 components of segmentation. 
Selections
Conditions
Aggregations
Setting up sliding or static date range
I am going to use a dataset for fictitious Shopping website checkout data.

<table>
<tr>
	<th>ItemType</th>
	<th>Price</th>
	<th>Geography</th>
	<th>Sex</th>
	<th>Discount</th>
	<th>AgeGroup</th>
	<th>CheckoutDate</th>
</tr>
<tr>
	<td>jeans</td>
	<td>100</td>
	<td>texas</td>
	<td>male</td>
	<td>20</td>
	<td>30</td>
	<td>1/9/2014</td>
</tr>
<tr>
	<td>skirt</td>
	<td>80</td>
	<td>arizona</td>
	<td>female</td>
	<td>10</td>
	<td>20</td>
	<td>1/10/2014</td>
</tr>
</table>


Selections:
Selections are the properties you select to visualize in a chart.
Every selection box has 3 components.
<ol>
<li> Autocomplete textbox dropdown combo.
	All the available properties are mapped to a dropdown textbox combo that helps you find the property you want to select.
</li>
<li>Dropdown prefix to signify the aggregation.
	This dropdown has <i>value, count, sum, min and max</i>. By default ‘“value” is selected which means that there is no aggregation. The other options pretty much self implies their purpose.
</li>
<li> A “+” that converts simple selection to complex selection.
	You can apply arithmetic operation between 2 or more properties to produce a derived selection. These type of selections are referred to as “Complex selections”. 
</li>
</ol>
A sql inspired select statement is dynamically built while you interact with selection boxes.

Complex selections:
You may have as many nested levels of complex selections as you wish. Ex: a + (b + (c * d)) + e. Every complex selection should have “Alias name” specified.


![](http://i.imgur.com/UBWmPb8.png?1)
Percentage change:For Line, area, numeric and scatter plots, you have the ability to specify the percentage change for the selections you make. For example, when you may select percentage change in the average of “price” over time.











