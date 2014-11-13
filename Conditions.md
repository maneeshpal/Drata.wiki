Drata allows you to apply complex conditions to filter out unwanted data from visualization. Conditions, like selections can be nested without any limitations to the depth. 

#####Expression
A sql inspired summary is dynamically generated while you build conditions for extra visibility.

<img src="http://i.imgur.com/6lnJIXD.png?1"></img> Converts a simple condition to compound/complex condition allowing you to nest conditions.

Ex: *(a > b)* is a simple condition 
Ex: *(a > b or (c < d && e = f))* is a complex/compound condition resulted via grouping one or more conditions thereby nesting your conditions.

Drata uses a left to right approach for non-nested conditions. 


For example, if your condition is *a > b or c = d and e < f*, then even though *and* has more precedence over *or*, the condition is processed from left to right. So, drata applies *a > b or c = d* condition followed by applying *and e < f* to the result of the previous result.

So, if you need to have an order of precedence, create a single complex condition by expanding a condition using  <img src="http://i.imgur.com/6lnJIXD.png?1"></img> and nest your operations inside it.

<img src="http://i.imgur.com/IMRKuwM.png?1"></img>


For example, *a > b or (c = d and e < f)*


The dropdown specifies whether the value you entered should be treated as numeric, boolean, string or date. The dropdown value gets preselected whenever you select a property against which the condition is set. You can always override the default type in the dropdown.