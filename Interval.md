When performing aggregation, an interval is expected for properties of type _numeric_ and _date_.

#####For track charts, the aggregation is performed on the property you select for

1. Track charts: _x-axis_
2. Comparison charts: _Group by_ and _Slice By_

If the type of property is of type _numeric_, you should specify a numeric interval to perform aggregation upon. 


If the type of property is of type _date_, the interval format would be in hours, minutes, seconds, days, month, quarter, year.


If the property is of type _string_ , no interval is required. 
Formatting the date intervals:


h => hour, m => minute, s => second, w => week, d => day


#####Examples:
1h2m => 1 hour + 2 minutes


1d2h3m => 1 day + 2 hours + 3 minutes.


You may also select _quarter, year, month_


These three intervals are static, you can't add numbers to them.


For example, You can't do 2quarter, 2year, 2month.