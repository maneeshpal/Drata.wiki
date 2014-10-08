The way aggregations are performed varies by the type of chart. So, it is critical to understand the resulting data points and be able to relate that to what logic was performed.
For clarity, I refer to Line, area, scatter and numeric charts to be Track charts.
What this means is that these 4 charts visualize changes in a particular property being visualized.
For example, when you select sum of price per day, these charts will visualize how price was changed by aggregating over 1 day period.
Pie and Bar charts are categorized as Comparison charts. As the name implies, these charts are more concerned about how a group compares to another depending on the aggregation selected. For example: select sum of price group by item.

Lets dig a bit deeper into how drata is wired up to process aggregations.

track charts have 3 components
<ol>
<li>the x-axis</li>
<li>split by</li>
<li>interval for timeseries</li>
</ol>

##### the x-axis
The x-axis can be any numeric or date property. You cannot have string/varchar property because it doesn't make sense :-)
For added convenience, you can see that x-axis property type dropdown supports "currency", which just means that the chart will show x-axis formatted as currency, for all other purposes it is treated as number.
When a property type is selected, the textbox dropdown combo filters the properties based on their type. You may specify a property that is not in the dropdown, because it is possible that drata doesn't show all the properties of your collection. This happens with schema-less/document based datasources like MongoDb, it is impossible to keep track of all the properties of all the items in a collection. However in Ms Sql server, drata will be able to find all the properties of the table being visualized.

#####split by
This is technically a "groupby", but rather than aggregating selections, this will split the results into separate components in chart, so if you are visualizing the number of checkouts per hour, you may split this by "region", which will show you the trend in number of checkouts per region.

#####Interval
If the type of property selected for x-axis is numeric, you may specify a numeric interval to perform aggregation upon. If the type of property selected for x-axis is date, the interval format would be in hours, minutes, seconds, days, month, quarter, year.
Formatting the date intervals:
h => hour, m => minute, s => second, w => week, d => day
examples:
1h2m => 1 hour + 2 minutes
1d2h3m => 1 day + 2 hours + 3 minutes.
You may also select "quarter, year, month"
These three intervals are static, you can't add numbers to them.
Example: You can't do 2quarter, 2year, 2month.
