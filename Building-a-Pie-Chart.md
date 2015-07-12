
The way data is segmented does not differ between Pie and Bar chart, although Bar chart is capable of displaying more groups than Pie Chart. 


To simplify the visualization, Drata displays a single Pie Chart per visualization. If your query ends up generating data that needs more than one Pie Chart to be visualized, each of those Pie charts can be toggled with the dropdown shown on the Widget.

This view you see below is the Widget Editor view. All the important functionalites are marked with bullet points.

[[images/widgets/piechart_widgetbuilder.png]]

1. <strong>Selections: </strong> The properties that you select to visualize. In the above illustration, the user selected two properties, <em>price</em> and <em>discount</em>. Every selection can be a composed of other nested selections. For example <em>select sum(price), sum(price - discount) etc..</em>See more about [[Selections]]

2. <strong>GroupBy :</strong>You can specify upto two levels of *GroupBy*. In the example illustration, the results are first grouped by <i>sex</i>, which splits the data into 2 different sets, one for <em>Male</em> and one for <em>female</em>. Since there are 2 selections to take care of, and the widget is designed to visualize a single pie chart at a time, only the pie chart resulting in <em>Sum of Price</em> for <em>Male</em> is displayed. Three more selections <em>sum of Price -> female</em>, <em>sum of Discount -> male</em>,<em>sum of Discount -> female</em> are behind the dropdown list shown at #5.

3. <strong>GroupBy level 2 :</strong> Now here is the tricky part. Drata knows that there are two selections, and on top of that, those selections are grouped by <em>Sex</em> and later by <em>ItemAgeGroup</em>. So, now each selection is assigned a group based on value of <em>Sex (male, female)</em>. Each of these groups is then grouped by <em>ItemAgeGroup</em> and aggregate functions are applied to the value of selections as specified. This results in 4 Pie Charts : (2 selections (price, discount) * 2 (male, female)). Each of those pie charts will show the aggregate result of selection, grouped by <em>ItemAgeGroup</em> as shown in #7.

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
			Pretty much basic, you can visualize the <em>count, avg, sum</em> of the selection.
		</td>
		<td style="width:65%"><h6>1 Pie Chart with 1 slice</h6> [[images/widgets/pie/pie_1s_0g_0g2.png]]
		<em>Figure 2.1</em>
		</td>
	</tr>
	<tr>
		<td>
			Grouping the above chart by Geography
		</td>
		<td>[[images/widgets/pie/pie_1s_1g_0g2.png]]
		<em>Figure 2.2</em></td>
	</tr>
	<tr>
		<td>
			<h6>1 selection, grouped by <em>sex</em> and then each of those groups is grouped by <em>Geography</em></h6>
			<em>sum</em> aggregate function is applied on <em>Price</em> for each geography. Each of these groups is further grouped by <em>sex</em>.
			This results in 2 pie charts. <em>count(price) for female</em>
			and <em>count(price) for male</em>, where <em>male and female</em> correspond to the values of <em>Sex</em>
			
		</td>
		<td>[[images/widgets/pie/pie_1s_1g_1g2.png]]
		<em>Figure 2.3</em></td>
	</tr>
	<tr>
		<td>
			<h6>2 properties (<em>price, discount</em>) are selected for visualization without any <em>GroupBy</em></h6>
			For Pie chart, inorder to compare the two properties selected, Drata requires you to apply aggregate functions over those selections.
			You will see the same approach in [[Building a Bar Chart]]
		</td>
		<td>[[images/widgets/pie/pie_2s_0g_0g2.png]]
		<em>Figure 2.4</em></td>
	</tr>
	<tr>
		<td>
			<h6>2 selections are selected for visualization grouped by <em>Sex</em></h6>
			This is same as <em>Figure 2.2</em>, except for we have selected 2 properties <em>Price, discount</em> to visualize, resulting in 2 pie charts that can be toggled by a dropdown.
		</td>
		<td>[[images/widgets/pie/pie_2s_1g_0g2.png]]
		<em>Figure 2.5</em></td>
	</tr>
	<tr>
		<td>
			<h6>2 selections grouped by <em>Sex</em> and then each of those groupes is grouped by <em>Geography</em> </h6>
			The resulting Pie Charts will be similar to Figure 2.3, except for this time, we have more than one property <em>Price, Discount</em> to visualize.
			We have 2 selections, which are grouped by <em>Sex</em>, resulting in 4 pie charts that can be toggled using a dropdown as shown in the illustration.

			1. <em>Sum of Price for female</em>
			2. <em>Sum of Price for male</em>
			3. <em>sum of Discount for female</em>
			4. <em>Sum of Discount for male</em>

			Each of these pie charts will have slices based on values of the second <em>GroupBy level 2</em> property as shown in the labels. 
		</td>
		<td>[[images/widgets/pie/pie_2s_1g_1g2.png]]
		<em>Figure 2.6</em></td>
	</tr>
</table>