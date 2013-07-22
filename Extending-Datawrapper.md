With 1.4.4 we introduced a new plugin system that you can use to customize and extend Datawrapper to your own needs. Our plugin architecture was heavily inspired by Wordpress.

### The basic architecture of a plugin

Creating a plugin is very easy. Just add a new folder inside  the [plugins](https://github.com/datawrapper/datawrapper/tree/master/plugins) folder and create a new text file with the name **package.json**. The syntax exactly follows the [package.json syntax using in node.js](http://package.json.nodejitsu.com), with the only exception that anything listed under "dependencies" is referring to other Datawrapper plugins instead of npm modules.

*/plugins/my-new-plugin/package.json*:  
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

#### Adding some functionality to the plugin

In order to customize the behavior of Datawrapper you want to write some new code. To do so you must create the plugin base class under the filename ``/plugins/my-new-plugin/plugin.php``.

In contrast to Wordpress plugins this scripts must define a class with a specific class name. The class name must start with *DatawrapperPlugin_* followed by the camel-cased plugin name. In our example this would be *DatawrapperPlugin_MyNewPlugin*. Furthermore the class must extend from *DatawrapperPlugin*. Once your plugin is installed, this class will be automatically loaded.

*/plugins/my-new-plugin/plugin.php*:

```php
class DatawrapperPlugin_MyNewPlugin extends DatawrapperPlugin {

   public function init() {
       // do some stuff here
   }

}
```




### Hooks-API


<a name="DatawrapperHooks_register" href="Extending Datawrapper#wiki-DatawrapperHooks_register">#</a> DatawrapperHooks::<b>register</b>(<i>hook_name</i>, <i>hook_function</i>)

Called by the plugins who want the *hook_function* to be executed by the core on certain occasions.

Example plugin that hooks into mail sending process:

```php    
function mymail($to, $subject, $body, $headers) {
   return mail($to, $subject, $body, $headers);
}
DatawrapperHooks::register('send_email', 'mymail');
```

<a name="DatawrapperHooks_execute" href="Extending Datawrapper#wiki-DatawrapperHooks_execute">#</a> DatawrapperHooks::<b>execute</b>(<i>hook_name</i>, <i>args</i>)

Called by the core to allow plugins execute their own code. This executes any function that has been registered for a hook.

Example code that sends mail via hook functions:

```php
DatawrapperHooks::execute(
   "send_email",
   "john@example.org",
   "Hello world",
   "Hi John, hope you're fine."
);
```

### Adding visualizations

#### DatawrapperVisualization::register( *plugin*, *vis_meta* )

Allows plugins to register new visualizations. With the first argument the plugin should pass a reference to itself, the second argument is the array that used to be stored in the visualizations meta.json.

```php
DatawrapperVisualization::register($this, array(
   "id" => "pie-chart",
   "extends" => "raphael-chart"
));
```