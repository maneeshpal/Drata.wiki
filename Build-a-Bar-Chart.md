A bar chart significantly differs from Line and Area in terms of how data is segmented.

This view you see below is the Widget Editor view. All the important functionalites are marked with bullet points.

[[images/widgets/barchart_widgetbuilder.png]]

1. <strong>Selections: </strong> There is no limit to the number of properties you select for visualization. Every selection can be a composed with other nested selections. For example <em>select sum(price), sum(price - discount) etc..</em>. In the above illustration, the user selected two properties, <em>price</em> and <em>discount</em>. Due to the aggregations applied, two bar charts have been generated, one for each selection. What you see in the illustration is the first bar chart, displaying the aggregation function <i>sum</i> over <i>price</i>.  See more about [[Selections]]

2. <strong>GroupBy :</strong>You can specify upto two levels of *GroupBy*. In the example illustration, the results are first grouped by <i>geography</i>, which splits the data into different sets based on the values of the property <i>geography</i> as shown in #7. 

3. <strong>GroupBy level 2 :</strong> Now here is the tricky part. Drata knows that there are two selections, and on top of that, those selections are grouped by <em>geography</em>. So, now Drata will take every selection and then for each of those, will grab every group <em>Ex:sum(price) for texas (geography group)</em> and splits it further based on <i>sex</i>, resulting in two bars for each <i>sex</i>, one for <i>male</i> and the other for <i>female</i>. The colors are differentiated using labels as shown in #5. This logic is explained in a tabular format below.

4. You need to specify a numeric or date interval depending upon whether you are grouping results using date/numeric properties. Since in this illustration, we are grouping by properties of type <em>string</em>, no interval is required. See more about [[Date Interval]]

5. Labels that distinguish between the groupings resulted via <em>GroupBy, GroupBy level2</em> in #2 and #3. If there is no <em>GroupBy level 2</em>, these labels will show the values of <em>GroupBy</em> property.

6. If your query results in multiple visualizations, this dropdown shows up, giving you the ability to toggle between those visualizations.

7. These labels pertain to <em>GroupBy</em> property specified in the query. 


<table>
	<tr>
		<th width="35%">Query</th>
		<th width="65%">Resulting Visualization</th>
	</tr>
	<tr>
		<td style="width:35%">
			<h6>1 selection, with <em>no GroupBy</em> and <em>no GroupBy level 2</em></h6>
			Pretty much basic, you can visualize the <em>count, avg, sum</em> of the selection
		</td>
		<td style="width:65%"><h6>1 Bar Chart with 1 bar</h6> [[images/widgets/bar/bar_1s_0g_0g2.png]]</td>
	</tr>
	<tr>
		<td>
			<h6>1 selection, grouped by Geography. No GroupBy level 2 specified</h6>
			<em>sum</em> aggregate function is applied on Price for each geography.
		</td>
		<td>[[images/widgets/bar/bar_1s_1g_0g2.png]]</td>
	</tr>
	<tr>
		<td>
			<h6>1 selection, grouped by <em>Geography</em> and <em>Sex</em></h6>
			<em>sum</em> aggregate function is applied on <em>Price</em> for each geography. Each of these groups is further grouped by <em>sex</em>.

			So, you will see each bar group split between <em>male</em> and <em>female</em>.
		</td>
		<td>[[images/widgets/bar/bar_1s_1g_1g2.png]]</td>
	</tr>
	<tr>
		<td>
			<h6>2 properties are selected for visualization without any <em>GroupBy</em></h6>
			Since this is Bar chart, inorder to compare the two properties selected, Drata requires you to apply aggregate functions over those selections.
			Just for brevity, you can see that in this visualization, we select average(price), and sum(discount).
			If this was a line chart, we could have visualized value of those properties over a date property or something else that can represent x-axis. 
			You will see this approach for Pie chart as well.
		</td>
		<td>[[images/widgets/bar/bar_2s_0g_0g2.png]]</td>
	</tr>
	<tr>
		<td>
			<h6>2 selections are selected for visualization grouped by <em>Geography</em></h6>
			In this scenario, all the selections you make will be visualized in a single bar chart with as many groups of bars, as there are selections.

			In the illustration, you can see <em>count of price</em> and <em>count of discount</em> are both visualized, with each group further split between geographies.
		</td>
		<td>[[images/widgets/bar/bar_2s_1g_0g2.png]]</td>
	</tr>
	<tr>
		<td>
			<h6>2 selections grouped by <em>Geography</em> and <em>Sex</em> </h6>
			In this illustration, we have multiple selections split twice between two _GroupBy_ properties. This results in 2 bar charts. 

			If you specify <em>GroupBy</em> and <em>GroupBy level2</em>, each selection will result in its own barchart. 

			These charts can be toggled using a dropdown as shown in the illustration.
		</td>
		<td>[[images/widgets/bar/bar_2s_1g_1g2.png]]</td>
	</tr>
</table>