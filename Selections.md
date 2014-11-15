Selections are the properties you select to visualize in a chart.
Every selection box has 3 components.
<ol>
<li> Autocomplete textbox dropdown.
	All the available properties are mapped to a dropdown textbox combo that helps you find the property you want to select.
</li>
<li>Dropdown prefix for aggregate function.
	This dropdown has <i>value, count, sum, min and max</i>. By default ‘“value” is selected which means that there is no aggregation. The other options apply aggregate functions to selected property.
</li>
<li> A  <img src="http://i.imgur.com/6lnJIXD.png?1"></img> that converts simple selection to compound selection which let's you apply arithmetic operation between 2 or more properties.
</li>
</ol>
A sql inspired select statement is dynamically built while you interact with selection boxes.

#####Compound/Complex selections
You may have as many nested levels of complex selections as you wish. Ex: a + (b + (c * d)) + e. Every complex selection should have “Alias name” specified.


![](http://i.imgur.com/UBWmPb8.png?2)


#####Percentage change
For Line, area, numeric and scatter plots, you have the ability to specify the percentage change for the selections you make. For example, In a line chart, when you may check percentage change for a property "price", then instead of rendering the value of price over time, the chart renders percentage change of the value of "price" over time.