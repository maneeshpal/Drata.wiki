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
