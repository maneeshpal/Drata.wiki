#####Dashboard
There is no limit to the number of dashboards you can have. Each dashboard can be tagged with an identifier, which essentially lets you organize your dashboards into groups. It is n - n relation between tags and dashboards. So, you may attach a dashboard to multiple tags and have each tag reference multiple dashboards. Dashboard can host multiple widgets.

#####Widgets
Each widget can be connected to a collection/table in a different data source, giving you the ability to draw analytics from different datasources on any given dashboard. A widget can be placed anywhere on a dashboard and is completely responsive. There are 24 different combination of width and height allowed for a widget. So, every dashboard can be unique in style. Widgets are cloneable, and you can have as many copies of the same widget as you want on different dashboards.

There are 3 components involved in creating a widget.
[Select the properties to visualize](https://github.com/maneeshpal/Drata/wiki/Selections) 
<ol>
<li> [Select the properties to visualize](https://github.com/maneeshpal/Drata/wiki/Selections) </li>
<li>Setup filters based on the criteria</li>
<li>[Apply aggregations if/when applicable](https://github.com/maneeshpal/Drata/wiki/Aggregations)</li>
<li>Set up date range for dynamically updatable widgets</li>
</ol>

this explanation should go elsewhere
The datasources should be set in config.json under /routes. You may have as many instances of Mongodb or Ms Sql server as you want. ‘Alias’ property should be unique to properly identify the datasource.