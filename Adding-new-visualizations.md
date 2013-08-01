A **visualization** is a unique entity on Datawrapper.

Visualizations are provided by [plugins].

### The anatomy of a visualization

#### The JavaScript renderer
The heart of each visualization is a JavaScript class that does the actual job of visualizing a [dataset](Dataset) in a [chart](Chart).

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

#### The visualization attributes

Every visualization is described by a.


To register the visualization you need to have create plugin that calls the PHP API [DatawrapperVisualization::register()](DatawrapperVisualization#wiki-DatawrapperVisualization_register).

