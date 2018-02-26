When performing aggregation, an interval is expected for properties of type _numeric_ and _date_.

##### For line, area and trend charts, the aggregation is performed if you specify an interval for x-axis.
##### For bar and pie, aggregation is performed when you set "groupby" and "groupby level 2" options in widget builder.

If the type of property is of type _numeric_, you should specify a numeric interval to perform aggregation upon. 


If the type of property is of type _date_, the interval format would be in hours, minutes, seconds, days, month, quarter, year. See [Formatting Date Intervals](/maneeshpal/Drata/wiki/Format-for-specifying-Date-Interval) for more information and examples.


If the property is of type _string_ , no interval is required.
