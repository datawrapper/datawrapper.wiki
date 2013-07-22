> [Wiki](Home) ▸ [[JavaScript-API-Reference]] ▸ **Visualization**

This page describes the structure of the JavaScript class for each visualization. All these classes must be under the namespace ``Datawrapper.Visualization``.

### Initialization

The visualization class is initialized using the **new** operator.

```javascript
var vis = new Datawrapper.Visualization.PieChart();
```

### API

visualization.render

<a name="vis_render" href="Visualization#wiki-vis_render">#</a> visualization.<b>render</b>(<i>container</i>)

Renders the visualization and appends it to the given *container* element. The default implementation of *render* is empty, it has to be implemented in the sub-classes for each visualization.

<a name="vis_keys" href="Visualization#wiki-vis_keys">#</a> visualization.<b>keys</b>()

Returns an array of strings that are used as *keys* within the visualization. Keys can be highlighted in the chart editor and a custom color can be assigned for each key. The default implementation looks for an axis named *labels* and returns its values if present.

<a name="vis_axes" href="Visualization#wiki-vis_axes">#</a> visualization.<b>axes</b>(<i>returnAsColumn</i>)

If called without parameters this returns an object with the axes ids as keys and the names/indexes of the assigned columns as values. If *returnAsColumns* is set to true, each column name/index will be replaced with the actual [column](Column) instance. Until we have the chart axes editor (coming in 2.0) this configuration is computed automatically from the axes definition in the [visualization meta attributes](Visualization-Meta-Attributes).

```javascript
lineChart.axes();
// returns { x: 'Date', y1: ['Germany', 'UK', 'France'], y2: false }
var firstLabel = barChart.axes(true).labels.val(0);
```

<a name="vis_setChart" href="Visualization#wiki-vis_setChart">#</a> visualization.<b>setChart</b>(<i>chart</i>)


<a name="vis_setTheme" href="Visualization#wiki-vis_setTheme">#</a> visualization.<b>setTheme</b>(<i>theme</i>)

Sets the theme for the visualization. Some properties are automatically copied from camel-case to CSS property syntax for convenience. Note that you don't have to explicitly call *setTheme* if you already called *setChart*.


<a name="vis_get" href="Visualization#wiki-vis_get">#</a> visualization.<b>get</b>(<i>key</i>, <i>default</i>)

This function can be used to retrieve [visualization options](Visualization Options). This is just a short-hand wrapper around [chart.get](Chart#chart_get).

```javascript
barChart.get('sort-values');  // true or false
```

Missing documentation:

* setTheme(theme)
* setSize(width, height)
* load(chart, callback)
* warn()
* translate()
* checkBrowserCompatibility()