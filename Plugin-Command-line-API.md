### Installing plugins

This is how you install a Datawrapper plugin via command-line:

```sh
> cd $DATAWRAPPER_HOME
# put the plugin code in the plugins/ folder 
> > git archive --remote=https://github.com/datawrapper/plugin-hello-world.git --format=zip --output="hello-world.zip" master
# unzip the plugin into plugins folder
> unzip -d plugins/hello-world hello-world.zip 
# install the plugin via command-line script
> php scripts/plugin.php install hello-world
Installed plugin hello-world.
```