When performing aggregation, an interval is expected for properties of type "numeric" and "date".

For track charts, the aggregation is performed on the property you select for
<ul>
<li>Track charts: x-axis</li>
<li>Comparison charts: "Group by" and "Slice By"</li>
</ul>
If the type of property is of type "numeric", you should specify a numeric interval to perform aggregation upon. 
If the type of property is of type "date", the interval format would be in hours, minutes, seconds, days, month, quarter, year.
Formatting the date intervals:
h => hour, m => minute, s => second, w => week, d => day
examples:
1h2m => 1 hour + 2 minutes
1d2h3m => 1 day + 2 hours + 3 minutes.
You may also select "quarter, year, month"
These three intervals are static, you can't add numbers to them.
Example: You can't do 2quarter, 2year, 2month.