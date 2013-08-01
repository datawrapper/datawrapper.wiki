<a name="title" href="Visualization-attributes#wiki-title">#</a> <b>title</b>

The name of the visualization as displayed in Datawrapper UI. Datawrapper expects a dictionary in the format ``{ "language": "title" }``. Hint: if this property is missing, Datawrapper won't display the visualization in the UI, so renaming the property to, say, "_title" is an easy way to temporarily disable a visualiztion.


```php
$attributes["title"] = __("Bar chart", "my-plugin");
```

<a name="extends" href="Visualization-attributes#wiki-extends">#</a> <b>extends</b>

Most visualization types on Datawrapper share common functionality, and **extends** is how you define which is the "parent" visualization type. This information is used by Datawrapper to load JS and CSS files of the parent visualization before loading the actual visualization. This is very useful if you want to provide visualizations as separate type although they are literally running on the same code. A good example for this is the [donut chart](https://github.com/datawrapper/datawrapper/tree/master/www/static/visualizations/donut-chart) which is essentially a [pie chart](https://github.com/datawrapper/datawrapper/tree/master/www/static/visualizations/donut-chart) with an inner radius > 0.

Note that it is not enough to define the parent vis in **extends**, but you need to actually extend from the parent JavaScript class in your visualizations code as well. See [donut-chart.js](https://github.com/datawrapper/datawrapper/blob/master/www/static/visualizations/donut-chart/donut-chart.js#L10) for reference.

Example:
```php
$attributes["extends"] = "pie-chart";
```

<a name="order" href="Visualization-attributes#wiki-order">#</a> <b>order</b>

This is used to sort the visualizations in the Datawrapper UI.

Example:
```php
$attributes["order"] = 100;
```

<a name="dimenstions" href="Visualization-attributes#wiki-dimenstions">#</a> <b>dimenstions</b>

Describes how many data dimensions the visualization is able to show. Can be set to 1 or 2 at the moment, as Datawrapper doesn't support more than two-dimensional datasets. If set to 1, Datawrapper displays a select element for picking the row that is going to be displayed.

Example:
```php
$attributes["dimensions"] = 2;
```

<a name="libraries" href="Visualization-attributes#wiki-libraries">#</a> <b>libraries</b>


If the visualization needs additional JavaScript libraries, they need to be named here. The base path for all the libraries is the static folder of your plugin.

Example:
```php
$attributes["libraries"] => array(
    "vendor/kartograph.min.js",
    "vendor/chroma.min.js"
);
```

<a name="options" href="Visualization-attributes#wiki-options">#</a> <b>options</b>

Here you can define additional options provided by the visualization. Everything defined here will be displayed in the visualization specific options. The first level is a key-value store, where the keys define the ID of each option an the values describe them.

For a complete list of option types, please check here.


Sometimes you need options only to be displayed under certain conditions. For instance, you don't need the text field for displaying a custom value if the checkbox "show custom value" is set to false. You can define such dependencies using the **depends-on** property of each option.

```js
"show-custom-value": {
    "type": "checkbox"
},
"custom-value": {
    "type": "text",
    "depends-on": {
        "show-custom-value": true
    }
}
```

<a name="locale" href="Visualization-attributes#wiki-locale">#</a> <b>locale</b>


Some visualizations need to display localizable text, such as "other" in pie charts or "stack percentages" in stacked column charts. These are not defined in core locale but in each visualizations meta.json. If a visualization extends another visualization it will inherit its locale, so the donut chart doesn't need to define "other", too.

```php
$attributes["locale"] = array(
    "other" => __("others", "pie-chart")
};
```

<a name="color-by" href="Visualization-attributes#wiki-color-by">#</a> <b>color-by</b>


By default the custom color selector in Datawrapper will allow users to define custom colors for each data series. Some visualizations, however, need different color strategies. In grouped column charts, color is needed to differentiate between the groups, for instance. Currently supported modes are "series", "row", and "hierarchy".

```json
"color-by": "row"
```