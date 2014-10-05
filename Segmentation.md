Segmentation:
Drata provides an elegant way to slice/dice and group your data. The way aggregations are done very closely resembles the way you would use aggregations on a sql query.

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


There are 3 components in building a widget.

<ol>
<li>Selections</li>
<li>Conditions</li>
<li>Aggregations</li>
<li>Setting up sliding or static date range</li>
</ol>