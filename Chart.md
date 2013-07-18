**Chart** is the core class for each Datawrapper chart. The concept of charts and visualizations might be confusing, so please read on to get the idea: A *chart* is an abstract wrapper around the [dataset](Dataset) and the 

Visualizations are used to render charts.

The following is a fictional API, used for discussion:

```javascript
var chart = dw.chart(attributes);
```

### Operating on charts

<a name="chart_get" href="Chart#wiki-chart_get">#</a> chart.<b>get</b>(<i>key</i>, <i>default</i>)

Retrieves one of the direct attributes of a chart (such as *id* or *type*) as well as any of the settings stored in the metadata JSON field.

```javascript
chart.get('id');
chart.get('metadata.describe.source-url');
```
