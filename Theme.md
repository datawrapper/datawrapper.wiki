> [Wiki](Home) ▸ [[JavaScript-API-Reference]] ▸ **Theme**

**Theme** is a very simple interface for adding new themes to Datawrapper.

<a name="dw_theme" href="Dataset#wiki-dw_dataset">#</a> dw.<b>theme</b>(<i>theme_id</i>)

Returns the theme with the given *theme_id*. The theme must be registered before.

<a name="dw_theme" href="Dataset#wiki-dw_dataset">#</a> dw.theme.<b>register</b>(<i>theme_id</i>, [<i>parent</i>, ]<i>attributes</i>)

Register a new theme to Datawrapper. If *parent* is given, the theme will extend all the properties of the parent theme (which must be registered before that).

### Operating with themes

<a name="dataset_columns" href="Dataset#wiki-dataset_columns">#</a> dataset.<b>columns</b>()

