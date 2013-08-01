> [Wiki](Home) ▸ [[JavaScript-API-Reference]] ▸ **Theme**

**Theme** is a very simple interface for adding new themes to Datawrapper.

<a name="dw_theme" href="Theme#wiki-dw_dataset">#</a> dw.<b>theme</b>(<i>theme_id</i>)

Returns the theme with the given *theme_id*. The theme must be registered before.

<a name="dw_theme" href="Theme#wiki-dw_dataset">#</a> dw.theme.<b>register</b>(<i>theme_id</i>, [<i>parent</i>, ]<i>attributes</i>)

Register a new theme to Datawrapper. If *parent* is given, the theme will extend all the properties of the parent theme (which must be registered before that).

### Operating with themes

<a name="theme_colors" href="Theme#wiki-theme_colors">#</a> theme.<b>colors</b>

Stores all kinds of colors that are defined in the theme. Most notably this includes the background color (``theme.colors.background``) and the color palette (``theme.colors.palette``).

<a name="theme_padding" href="Theme#wiki-theme_padding">#</a> theme.<b>padding</b>

This is an object with the keys *left*, *right*, *bottom*, and *top*, defining the padding in pixels.

For more, please refer to [dw.theme.base.js](https://github.com/datawrapper/datawrapper/blob/develop/dw.js/src/dw.theme.base.js).