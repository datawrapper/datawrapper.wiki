This guide describes how you migrate your themes to the new plugin architecture as released with Datawrapper 1.4.

( **tl;dr**: just follow this [diff](https://github.com/pudo/datawrapper-spon-theme/pull/1/files))

The first thing to notice is that a plugin can register multiple themes. Often we have the situation that a newsroom needs different layouts for different sections of their website.

### What changes?

For this example we assume that you're working at a company called ACME, so you're theme id is *"acme"* (lowercase preferred).

Before | After | Notes
-------|-------|-------
theme.js | /static/acme.js | The 'theme JS' becomes just one of many possible theme JavaScript files included in the plugin, so it needed to be renamed with the theme id.
theme.css | /static/acme.css | Same for theme styles
acme.twig | /templates/acme.twig | The theme template goes into /templates, then it will be copied to /templates/plugins/ during install
mylogo.png | /static/mylogo.png | Any static file goes into /static, otherwise they won't be accessible via HTTP
– | package.json | Contains the plugin name, version, author and repository. 
– | plugin.php | The plugin class. This is where themes need to be registered. See below for an example.
meta.json | – | The theme meta information goes partly into plugin.php and package.json

### Theme ID vs plugin ID

As stated above plugins can provide multiple themes. For this reason the plugin id is not the same as the theme id.

**Theme IDs** needs to be unique within the other themes, so it is a good idea to use your company name, e.g. *“acme”*. If you need multiple themes, append a dash and some identifier, e.g. *"acme-dark"* or *"acme-sports"*.

**Plugin IDs** needs to be unique within all the other plugins. If you plugin only provides themes (which is a good idea), we recommend that it's name starts with *"theme-"*. So a common practice would be to name your plugin *"theme-acme"*.

### What is this plugin.php thing doing?

On Datawrapper every plugin that needs to hook into the core to provide some new features need to define a plugin class in a file called ``plugin.php``. This file should live in the root folder of your plugin.

The class name need to start with *DatawrapperPlugin_* to avoid name collisions, and it should extend from *DatawrapperPlugin*. After the underscore we expect the camelcased plugin ID. In our previous example, the plugin id *"theme-acme"* relates to the class *"DatawrapperPlugin_ThemeAcme"*.

```php
<?php

class DatawrapperPlugin_ThemeAcme extends DatawrapperPlugin {

    // the core will call the init() function during start
    public function init() {
        // let's register our main theme
        DatawrapperTheme::register($this, array(
            'id' => 'acme',
            'assets' => array('mylogo.png')
        ));
    }
}
```

If you want to register multiple themes just add more DatawrapperTheme::register() calls:

```php
<?php

class DatawrapperPlugin_ThemeAcme extends DatawrapperPlugin {

    // the core will call the init() function during start
    public function init() {
        // let's register our main theme
        DatawrapperTheme::register($this, array(
            'id' => 'acme',
            'assets' => array('mylogo.png')
        ));
        // let's register another theme
        DatawrapperTheme::register($this, array(
            'id' => 'acme-dark',
            'assets' => array('mylogo.png'),
            'extends' => 'acme'  // sub-themes should extend from the main theme
        ));
    }
}
```

### Wrapping it up

So after all, the directory structure for your theme plugin would look like this:
 
    theme-acme/
        package.json  
        plugin.php  
        static/  
            acme.js
            acme.css
            acme-dark.js
            acme-dark.css
            mylogo.png
        templates/
            acme.twig


### tl;dr - Github diff of a theme migration

https://github.com/pudo/datawrapper-spon-theme/pull/1/files