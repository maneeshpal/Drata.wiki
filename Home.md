overview

### Drata is a simple data visualization tool built with primary focus on data segmentation.

how it works ?

Drata is a self hosted software that can be deployed in your local network. It connects to your existing database(s) and provides you the tools for analyzing your data without any limitations. Well, that might be a little strong claim, but Drata is schema agnostic, and relies on the user to determine the validity of data queries.
Drata currently supports Mongodb and MS Sql Server. More integrations are being actively developed.
Drata is a single page app, that runs on Node, and the visualizations are powered by D3 js. It currently supports a light theme and dark theme. 

Dashboards & widgets:

There is no limit to the number of dashboards you can have. Dashboard can host multiple widgets. Each dashboard can be tagged with an identifier, which essentially lets you organize your dashboards into groups. It is n - n relation between tags and dashboards. So, you may attach a dashboard to multiple tags and have each tag reference multiple dashboards. 

Each widget can be connected to a collection/table in a different data source, giving you the ability to draw analytics from different datasources on any given dashboard. A widget can be placed anywhere on a dashboard and is completely responsive. There are 24 different combination of width and height allowed for a widget. So, every dashboard can be unique in style. Widgets are cloneable, and you can have as many copies of the same widget as you want on different dashboards.

The datasources should be set in config.json under /routes. You may have as many instances of Mongodb or Ms Sql server as you want. ‘Alias’ property should be unique to properly identify the datasource.