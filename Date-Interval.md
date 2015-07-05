When performing aggregation, an interval is expected for properties of type _numeric_ and _date_.

#####For track charts, the aggregation is performed on the property you select for

1. Track charts <em>(line, area, trend)</em>: _x-axis_
2. Comparison charts <em>(bar, pie)</em>: _Group by_ and _Slice By_

If the type of property is of type _numeric_, you should specify a numeric interval to perform aggregation upon. 


If the type of property is of type _date_, the interval format would be in hours, minutes, seconds, days, month, quarter, year. See [Formatting Date Intervals](/maneeshpal/Drata/wiki/Format-for-specifying-Date-Interval) for more information and examples.


If the property is of type _string_ , no interval is required.
