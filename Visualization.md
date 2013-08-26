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

<a name="vis_chart" href="Visualization#wiki-vis_chart">#</a> visualization.<b>chart</b>(<i>chart</i>)

Sets the chart for the visualization and automatically sets the theme assigned to the chart.

<a name="vis_theme" href="Visualization#wiki-vis_setTheme">#</a> visualization.<b>theme</b>(<i>theme</i>)

Sets the theme for the visualization. Some properties are automatically copied from camel-case to CSS property syntax for convenience. Note that you don't have to explicitly call *theme* if you already called *setChart*.

<a name="vis_get" href="Visualization#wiki-vis_get">#</a> visualization.<b>get</b>(<i>key</i>, <i>default</i>)

This function can be used to retrieve [visualization options](Visualization Options). This is just a short-hand wrapper around [chart.get](Chart#wiki-chart_get).

```javascript
barChart.get('sort-values');  // true or false
barChart.chart.get('metadata.visualize.sort-values');  // does the same as above
```

<a name="vis_size" href="Visualization#wiki-vis_size">#</a> visualization.<b>size</b>(<i>width</i>, <i>height</i>)

This is used by the core to set the desired dimensions of the visualization, depending on the total window size and other HTML content such as title, description, footer, etc. If called with no arguments the function returns the previously set width and height as array.

<a name="vis_checkBrowserCompatibility" href="Visualization#wiki-vis_checkBrowserCompatibility">#</a> visualization.<b>checkBrowserCompatibility</b>()

This function is called by the core to check if a visualization can be rendered in the current environment (browser). If it returns false, the chart is redirected to a static replacement. By default this function returns true, so if a visualization depends on modern browser technologies, such as SVG, you should implement it to test for SVG availability.

```javascript
// excerpt from raphael-chart.js

checkBrowserCompatibility: function() {
   return window['Raphael'] && Raphael.type;
}
```

Missing documentation:

* warn()
* translate()
* checkBrowserCompatibility()