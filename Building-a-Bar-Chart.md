A bar chart significantly differs from Line and Area in terms of how data is segmented.

This view you see below is the Widget Editor view. All the important functionalites are marked with bullet points.

[[images/widgets/barchart_widgetbuilder.png]]

1. <strong>Selections: </strong> There is no limit to the number of properties you select for visualization. Every selection can be a composed with other nested selections. For example <i>select sum(price), sum(price - discount) etc..</i>. In the above illustration, the user selected two properties, <i>price</i> and <i>discount</i>. Due to the aggregations applied, two bar charts have been generated, one for each selection. What you see in the illustration is the first bar chart, displaying the aggregation function <i>sum</i> over <i>price</i>.  See more about [[Selections]]

2. <strong>GroupBy :</strong>You can specify upto two levels of *GroupBy*. In the example illustration, the results are first grouped by <i>geography</i>, which splits the data into different sets based on the values of the property <i>geography</i> as shown in #7. 

3. <strong>GroupBy level 2 :</strong> Now here is the tricky part. Drata knows that there are two selections, and on top of that, those selections are grouped by <i>geography</i>. So, now Drata will take every selection and then for each of those, will grab every group Ex:<i>sum(price) for texas (geography group)</i> and splits it further based on <i>sex</i>, resulting in two bars for each <i>sex</i>, one for <i>male</i> and the other for <i>female</i>. The colors are differentiated using labels as shown in #5. This logic is explained in a tabular format below.

4. You need to specify a numeric or date interval depending upon whether you are grouping results using date/numeric properties. Since in this illustration, we are grouping by properties of type <i>string</i>, no interval is required. See more about [[Date Interval]]

5. Labels that distinguish between the groupings resulted via <i>GroupBy, GroupBy level2</i> in #2 and #3. If there is no <i>GroupBy level 2</i>, these labels will show the values of <i>GroupBy</i> property.

6. If your query results in multiple visualizations, this dropdown shows up, giving you the ability to toggle between those visualizations.

7. These labels pertain to <i>GroupBy</i> property specified in the query. 


<table>
	<tr>
		<th>Selections</th>
		<th>GroupBy</th>
		<th>GroupBy level 2</th>
		<th>summary</th>
		<th>Resulting Visualization</th>
	</tr>
	<tr>
		<td>1 property</td>
		<td>No</td>
		<td>No</td>
		<td>Pretty much useless, unless you want to see the <em>count, avg, sum</em> of the selection</td>
		<td><h6>1 Bar Chart with 1 bar</h6> [[images/widgets/bar/bar_1s_0g_0g2.png]]</td>
	</tr>
	<tr>
		<td>1 property</td>
		<td>yes</td>
		<td>No</td>
		<td></td>
		<td>[[images/widgets/bar/bar_1s_1g_0g2.png]]</td>
	</tr>
	<tr>
		<td>1 property</td>
		<td>yes</td>
		<td>yes</td>
		<td></td>
		<td>[[images/widgets/bar/bar_1s_1g_1g2.png]]</td>
	</tr>
	<tr>
		<td>2 or more properties</td>
		<td>No</td>
		<td>No</td>
		<td></td>
		<td>[[images/widgets/bar/bar_2s_0g_0g2.png]]</td>
	</tr>
	<tr>
		<td>2 or more properties</td>
		<td>yes</td>
		<td>No</td>
		<td></td>
		<td>[[images/widgets/bar/bar_2s_1g_0g2.png]]</td>
	</tr>
	<tr>
		<td>2 or more properties</td>
		<td>yes</td>
		<td>yes</td>
		<td></td>
		<td>[[images/widgets/bar/bar_2s_1g_1g2.png]]</td>
	</tr>
</table>
