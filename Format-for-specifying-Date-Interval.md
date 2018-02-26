Drata uses a special format to specify date intervals in order to simplify the way you can communicate them when building a widget.

This format is used when specifying date interval when Grouping data on charts, and when specifying a dynamic date range.

h => hour, m => minute, s => second, w => week, d => day


##### Examples:
<table>
<tr><th>format</th><th>resolution</th><th>Description</th></tr>
<tr>
<td>1h2m</td>
<td>1 hour + 2 minutes</td>
<td></td>
</tr>
<tr>
<td>1d2h3m5s</td>
<td>1 day + 2 hours + 3 minutes + 5 seconds</td>
<td></td>
</tr>
<tr>
<td>1y</td>
<td> 365 days (this does not resolve to 1 calendar year) </td>
<td></td>
</tr>
<tr>
<td>1w</td>
<td>7 days</td>
<td></td>
</tr>
<tr>
<td>2w</td>
<td>14 days</td>
<td></td>
</tr>
<tr>
<td>week</td>
<td>a calendar week</td>
<td>Data is grouped by 1 week intervals starting <em>Sunday</em> and ending on <em>Saturday</em> of a calendar week</td>
</tr>
<tr>
<td>month</td>
<td>calendar month</td>
<td>Grouped by <em>Jan, Feb, March</em> ...etc. You cannot do <em>1month, 2month ...</em></td>
</tr>
<tr>
<td>quarter</td>
<td>3 calendar months</td>
<td>12 calendar months of a year are grouped into 4 month intervals. <em>Jan, Feb, March</em> being first Quarter, <em>April, May, June</em> being second Quarter, <em>July, Aug, Sept</em> being 3rd Quarter, <em>Oct, Nov, Dec</em> being the last 4th Quarter</td>
</tr>
<tr>
<td>year</td>
<td>calendar year</td>
<td>Data is grouped by calendar year. If you need to group by a certain number of years, you need to use <em>1y, 2y</em> ..etc. You cannot do <em>2year, 3year...</em> </td>
</tr>
</table>