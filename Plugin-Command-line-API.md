### Installing plugins

This is how you install a Datawrapper plugin via command-line:

```sh
> cd $DATAWRAPPER_HOME
# put the plugin code in the plugins/ folder 
> git clone https://github.com/datawrapper/plugin-hello-world.git plugins/hello-world
# install the plugin via command-line script
> php scripts/plugin.php install hello-world
Installed plugin hello-world.
```