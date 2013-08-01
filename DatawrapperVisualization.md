**DatawrapperVisualization** is a part of the PHP-API of Datawrapper. 


<a name="DatawrapperVisualization_register" href="DatawrapperVisualization#wiki-DatawrapperVisualization_register">#</a> DatawrapperVisualization::<b>register</b>(<i>$plugin</i>, <i>$attributes</i>)

Registers a new visualization to Datawrapper. Here is a complete list of all [visualization attributes](Visualization-attributes).

```php
// code executed within your plugins init function
$attributes = array(
   "id" => "line-chart"
   "title" => "Line chart",
   "extends" => "raphael-chart",
   ...
);
DatawrapperVisualization::register($this, $attributes);
```

<a name="DatawrapperVisualization_get" href="DatawrapperVisualization#wiki-DatawrapperVisualization_get">#</a> DatawrapperVisualization::<b>get</b>(<i>$vis_id</i>)

Returns the attribute array of the visualization *$vis_id*.

<a name="DatawrapperVisualization_all" href="DatawrapperVisualization#wiki-DatawrapperVisualization_all">#</a> DatawrapperVisualization::<b>all</b>(<i>$sort</i> = 'order')

Returns a list of all attribute arrays. The visualizations can be sorted either by the *order* attribute or by the traversing the dependency trees so that requirements are met.
