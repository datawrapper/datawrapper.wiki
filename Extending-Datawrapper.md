> [Wiki](Home) ▸ **Extending Datawrapper**

With 1.5 we introduced a new plugin system that you can use to customize and extend Datawrapper to your own needs. Our plugin architecture was heavily inspired by Wordpress.

* [[Adding new visualizations]]


### The basic architecture of a plugin

Creating a plugin is very easy. Just add a new folder inside  the [plugins](https://github.com/datawrapper/datawrapper/tree/master/plugins) folder and create a new text file with the name **package.json**. The syntax exactly follows the [package.json syntax using in node.js](http://package.json.nodejitsu.com), with the only exception that anything listed under "dependencies" is referring to other Datawrapper plugins instead of npm modules.

* */plugins/my-new-plugin/package.json*:  
  ```json
  {
      "name": "my-new-plugin",
      "version": "0.1"
  }
  ```

And that's it. You have now written a new dummy plugin that does nothing at all. You can install it using

```bash
$ php /path/to/datawrapper/scripts/plugin.php install my-new-plugin
Installed plugin my-new-plugin.
```

It's a good idea to create an alias for the plugin install script, so next time you only have to type ``dw_plugin install my-new-plugin``:

```
$ alias dw_plugin='php /path/to/datawrapper/scripts/plugin.php'
```

### Adding some functionality to the plugin

In order to customize the behavior of Datawrapper you want to write some new code. To do so you must create the plugin base class under the filename ``/plugins/my-new-plugin/plugin.php``.

In contrast to Wordpress plugins this scripts must define a class with a specific class name. The class name must start with *DatawrapperPlugin_* followed by the camel-cased plugin name. In our example this would be *DatawrapperPlugin_MyNewPlugin*. Furthermore the class must extend from *DatawrapperPlugin*. Once your plugin is installed, this class will be automatically loaded. After all plugins are loaded, the *init()* function of each plugin is executed.

* */plugins/my-new-plugin/plugin.php*:  
  ```php
  class DatawrapperPlugin_MyNewPlugin extends DatawrapperPlugin {
  
     public function init() {
         // do some stuff here
     }
  
  }
  ```

In the next section we will cover the hook system which allows you to add new functionality to Datawrapper.

### Providing static assets with a plugin

In contrast to Wordpress, Datawrapper plugins are located *outside* the web root (/www). That means that by default, no plugin file can be accessed via web url...

### Adding visualizations

#### DatawrapperVisualization::register( *plugin*, *vis_meta* )

Allows plugins to register new visualizations. With the first argument the plugin should pass a reference to itself, the second argument is the array that used to be stored in the visualizations meta.json.

```php
DatawrapperVisualization::register($this, array(
   "id" => "pie-chart",
   "extends" => "raphael-chart"
));
```