
A bar chart significantly differs from Line and Area in terms of how data is segmented.

The way data is segmented does not differ between Pie and Bar chart, although Bar chart is capable of displaying more groups than Pie Chart. 
To simplify the visualization, Drata displays a single Pie Chart per visualization. If your query ends up generating data that needs more than one Pie Chart to be visualized, each of those Pie charts can be toggled with the dropdown shown on the Widget.

This view you see below is the Widget Editor view. All the important functionalites are marked with bullet points.

[[images/widgets/piechart_widgetbuilder.png]]

1. <strong>Selections: </strong> The properties that you select to visualize. In the above illustration, the user selected two properties, <em>price</em> and <em>discount</em>. Every selection can be a composed of other nested selections. For example <em>select sum(price), sum(price - discount) etc..</em>See more about [[Selections]]

2. <strong>GroupBy :</strong>You can specify upto two levels of *GroupBy*. In the example illustration, the results are first grouped by <i>sex</i>, which splits the data into 2 different sets, one for <em>Male</em> and one for <em>female</em>. Since there are 2 selections to take care of, and the widget is designed to visualize a single pie chart at a time, only the pie chart resulting in <em>Sum of Price</em> for <em>Male</em> is displayed. Three more selections <em>sum of Price -> female</em>, <em>sum of Discount -> male</em>,<em>sum of Discount -> female</em> are behind the dropdown list shown at #5.

3. <strong>GroupBy level 2 :</strong> Now here is the tricky part. Drata knows that there are two selections, and on top of that, those selections are grouped by <em>Sex</em> and later by <em>ItemAgeGroup</em>. So, now each selection is assigned a group based on value of <em>Sex (male, female)</em>. Each of these groups is then grouped by <em>ItemAgeGroup</em> and aggregate functions are applied to the value of selections as specified. This results in 4 Pie Charts : (2 selections * 2 (male, female)). Each of those pie charts will show the aggregate result of selection, grouped by <em>ItemAgeGroup</em> as shown in #7.

4. You need to specify a numeric or date interval depending upon whether you are grouping results using date/numeric properties. Since in this illustration, we are grouping by properties of type <em>string</em>, no interval is required. See more about [[Date Interval]]

5. If your query results in multiple visualizations, this dropdown shows up, giving you the ability to toggle between those visualizations.

6. Labels that distinguish between the groupings resulted via <em>GroupBy, GroupBy level2</em> in #2 and #3. If there is no <em>GroupBy level 2</em>, these labels will show the values of <em>GroupBy</em> property.

7. Same as #6. 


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
		<td style="width:65%"><h6>1 Pie Chart with 1 slice</h6> [[images/widgets/pie/pie_1s_0g_0g2.png]]</td>
	</tr>
	<tr>
		<td>
			<h6>1 selection, grouped by Geography. No GroupBy level 2 specified</h6>
			<em>sum</em> aggregate function is applied on Price for each geography.
		</td>
		<td>[[images/widgets/pie/pie_1s_1g_0g2.png]]</td>
	</tr>
	<tr>
		<td>
			<h6>1 selection, grouped by <em>Geography</em> and <em>Sex</em></h6>
			<em>sum</em> aggregate function is applied on <em>Price</em> for each geography. Each of these groups is further grouped by <em>sex</em>.

			So, you will see each bar group split between <em>male</em> and <em>female</em>.
		</td>
		<td>[[images/widgets/pie/pie_1s_1g_1g2.png]]</td>
	</tr>
	<tr>
		<td>
			<h6>2 properties are selected for visualization without any <em>GroupBy</em></h6>
			Since this is Bar chart, inorder to compare the two properties selected, Drata requires you to apply aggregate functions over those selections.
			Just for brevity, you can see that in this visualization, we select average(price), and sum(discount).
			If this was a line chart, we could have visualized value of those properties over a date property or something else that can represent x-axis. 
			You will see this approach for Pie chart as well.
		</td>
		<td>[[images/widgets/pie/pie_2s_0g_0g2.png]]</td>
	</tr>
	<tr>
		<td>
			<h6>2 selections are selected for visualization grouped by <em>Geography</em></h6>
			In this scenario, all the selections you make will be visualized in a single bar chart with as many groups of bars, as there are selections.

			In the illustration, you can see <em>count of price</em> and <em>count of discount</em> are both visualized, with each group further split between geographies.
		</td>
		<td>[[images/widgets/pie/pie_2s_1g_0g2.png]]</td>
	</tr>
	<tr>
		<td>
			<h6>2 selections grouped by <em>Geography</em> and <em>Sex</em> </h6>
			In this illustration, we have multiple selections split twice between two _GroupBy_ properties. This results in 2 bar charts. 

			If you specify <em>GroupBy</em> and <em>GroupBy level2</em>, each selection will result in its own barchart. 

			These charts can be toggled using a dropdown as shown in the illustration.
		</td>
		<td>[[images/widgets/pie/pie_2s_1g_1g2.png]]</td>
	</tr>
</table>