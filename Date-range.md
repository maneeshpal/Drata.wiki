Date range serves as top level date filter, and can be considered as a top level condition. For a proper setup, Drata expects your table/collection to have a date property/column. This can be the date created or any other date property.

There are 2 date types of date range settings.
    1. Static date range
    2. Dynamic date range

#####Static date range
![](http://i.imgur.com/G9yxoih.png?1)


Static range is just the min and max date filter. It does not change over time since you will select a hardcoded date.

#####Dynamic date range
![](http://i.imgur.com/wyYKy15.png?1)


This is considered to be a sliding date range tha causes the results to change over time. When selected, you will see a slider and a dropdown. The dropdown signifies whether the interval being set is of type *minute, hours, months or years*, while you can use the slider to set a range.


An expression is dynamically generated based on the date interval you selected.