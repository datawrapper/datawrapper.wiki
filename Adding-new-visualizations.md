A **visualization** is a unique entity on Datawrapper.

Visualizations are provided by [plugins].

### The anatomy of a visualization



#### The container plugin

Each visualization needs to be registered at the Datawrapper core. To do so you need a plugin. One plugin can add a single visualization or multiple visualizations at the same time. To the [registration call](https://github.com/datawrapper/datawrapper/wiki/DatawrapperVisualization#wiki-DatawrapperVisualization_register) you pass an instance of the container plugin and the [attributes array](Visualization-attributes). These attributes will control a lot of things, starting with the title that is shown in the [chart editor](Chart editor) up to the options it provides for users to customize the rendering.

```php
class MySimplePlugin extends DatawrapperPlugin {

   function init() {
       $attributes = array(
           "id" => "my-simple-vis",
           "title" => "My simple visualization"
       );
       DatawrapperVisualization::register($this, $attributes);
   }

}
```

#### The JavaScript renderer

The real heart of each visualization is a JavaScript class that does the actual job of visualizing a [dataset](Dataset) in a [chart](Chart).

```javascript
(function() {

   dw.visualization.register('my-vis', {

      render: function(container) {
         // the element is where we should append the vis
         container.append('<p>This could be your next visualization</p>');
      }

   });

}).call(this);
```
