Line Chart and Area Chart are functionally the same, but differ in look and feel.


This documentation shows line chart but everything explained here applies to Area Chart as well.


###### Below is Widget Editor view showing preview on the right and query builder to the left. All the bullet pointers are explained below the figure.

[[images/widgets/linechart_widgetbuilder.png]]
###### Figure 1


1. <h6>Selections</h6>You may select as many properties as you wish to be visualized. If you did not specify "split by" as shown in #4, every selection, will result in a new line, one each for each selection on a single line chart. If you specify "split by" as shown in #4, each selection you make will result in a new line chart resulting in multiple line charts that can toggled as shown in #7. [See more about selections](/maneeshpal/Drata/wiki/configuration)

2. <h6>% change</h6> Selecting this option will visualize percent change in the value of selection over specified interval in your x-axis. <h6>Distinct</h6> By selecting this option, duplicate values of the property you selected will be eliminated. This is usefull when working with de-normalized data structures.
3. <h6>x-axis</h6> You may select any <em>numeric, date</em> properties to represent your x-axis. Specifying an interval will group the results within the interval specified. [See more about intervals](/maneeshpal/Drata/wiki/)
4. <h6>Split By</h6> Allows you to split the data into groups based on the value of the property you select using the dropdown. Every group is visualized as a line in the same line chart.
5. <h6>Filter Aggregations</h6> In simple terms, this serves <em>groupby -> having</em> clause in sql. This filters the resulting data after processing the query, essentially filtering out unwanted data post aggregation. For reference <em>groupby price having sum(price) > 100 ... etc</em>
6. These labels each represent a line in the chart. These labels are the values of property you chose to split your selection with. This example shows 2 properties <em>price, and discount </em> being split by the property <em>sex</em> resulting in two lines, one for <em>male</em> and one for <em>female</em>
7. The way you group properties, result in multiple visualizations. Under these situations, those multiple line charts can be toggled using the dropdown.
8. Tabular view of data being visualized.

<table>
	<tr>
		<th>Selections</th>
		<th>Split By</th>
		<th>Visualization</th>
		<th>Reason</th>
	</tr>
	<tr>
		<td>1 property</td>
		<td><No/td>
		<td>1 Line Chart with 1 line</td>
		<td>y-axis will be either the value or aggregate function of the property selected depending on whether an interval is selected for x-axis</td>
	</tr>
	<tr>
		<td>2 or more properties</td>
		<td>No</td>
		<td>1 Line Chart with lines, each corresponding to the a property selected</td>
		<td>While visualizing more than one property with different range of values may throw off the visualization since they share the same y-axis. In that case, its better to create a different widget to visualize extra properties.</td>
	</tr>
	<tr>
		<td>1 property</td>
		<td>yes</td>
		<td>1 Line Chart with multiple lines, each corresponding to the grouping based on the property selected in "split by" (see #4) column.</td>
		<td></td>
	</tr>
	<tr>
		<td>2 or more properties</td>
		<td>yes</td>
		<td>Multpile Line Charts with multiple lines each corresponding to the "split by" (see #4)</td>
		<td>In this scenario, every selection you add results in a new Line Chart since you also specified "split by". Each of these charts will have the selection split across the value of "split by", thus resulting in as many lines as there are unique groups in "split by" property.</td>
	</tr>
</table>

[[images/widgets/linechart_widget.png]]
[[images/widgets/linechart_Tabular_dataview.png]]
[[images/widgets/linechart_tabular.png]]