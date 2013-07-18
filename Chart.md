**Chart** is the core class for each Datawrapper chart. The concept of charts and visualizations might be confusing, so please read on to get the idea: A *chart* is an abstract wrapper around the [dataset](Dataset) and the 

Visualizations are used to render charts.

The following is a fictional API, used for discussion:

```javascript
var chart, vis;

vis = dw.visualization.LineChart();

chart = dw.chart(attributes);
chart.dataset().done(function() {
   chart.render($('.chart'));
});
```