Selections are the properties you select to visualize in a chart.
Every selection box has 3 components.
<ol>
<li> Autocomplete textbox dropdown combo.
	All the available properties are mapped to a dropdown textbox combo that helps you find the property you want to select.
</li>
<li>Dropdown prefix to signify the aggregation.
	This dropdown has <i>value, count, sum, min and max</i>. By default ‘“value” is selected which means that there is no aggregation. The other options pretty much self implies their purpose.
</li>
<li> A  <img src="http://i.imgur.com/6lnJIXD.png?1"></img> that converts simple selection to complex selection.
	You can apply arithmetic operation between 2 or more properties to produce a derived selection. These type of selections are referred to as “Complex selections”. 
</li>
</ol>
A sql inspired select statement is dynamically built while you interact with selection boxes.

Complex selections:
You may have as many nested levels of complex selections as you wish. Ex: a + (b + (c * d)) + e. Every complex selection should have “Alias name” specified.


![](http://i.imgur.com/UBWmPb8.png?1)
Percentage change:For Line, area, numeric and scatter plots, you have the ability to specify the percentage change for the selections you make. For example, when you may select percentage change in the average of “price” over time.