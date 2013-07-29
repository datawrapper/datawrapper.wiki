Visualizations can define **options** that are shown to the user in the chart editor.

### Defining options for a visualization

Options are defined in the visualization meta attributes.

#### Conditional options

Sometimes a certain option makes sense only under certain circumstances. For instance, there is no point of allowing the user to color negative values with a special color if the current dataset only contains positive values at all.

So, what we would do is this:

```php
"color-negative" => array(
    "type" => "checkbox",
    "label" => "Use different color for negative values",
    "depends-on" => array(
        "chart.min_value[bars]" => "<0"
    )
)
```

### Default option types

Datawrapper comes with a few core option types:

* checkbox
* radio
* text
* select

### Creating custom option types

Furthermore Datawrapper can easily be extended with more advanced option types.

