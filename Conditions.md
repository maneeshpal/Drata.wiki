#####Expression
This summary is a sql representation of conditions you build. It is generated dynamically as you build the conditions

<img src="http://i.imgur.com/6lnJIXD.png?1"></img> Converts a simple condition to compound/complex condition.
Ex: (a > b) is a simple condition 
Ex: (a > b or (c < d && e = f)) is a compound condition resulted via grouping one or more conditions
This allows you to group conditions.

The dropdown specifies whether the value you entered should be treated as numeric, boolean, string or date. The dropdown value gets preselected whenever you select a property against which the condition is set. You can always override the default type in the dropdown.