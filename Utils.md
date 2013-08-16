> [Wiki](Home) ▸ [[JavaScript-API-Reference]] ▸ **Utils**

**dw.utils** is the namespace for some useful helper functions that are used in different places during chart rendering.

<a name="dw_utils_minMax" href="Utils#wiki-dw_utils_minMax">#</a> dw.utils.<b>minMax</b>(<i>columns</i>)

Returns the absolute data range of a given set of columns.

<a name="dw_utils_dateFormat" href="Utils#wiki-dw_utils_dateFormat">#</a> dw.utils.<b>dateFormat</b>(<i>daysDelta</i>)

Returns a D3 time format for customizing the date display on time scales. The actual format partly depends on *daysDelta* which is the number of days covered in the data range.

<a name="dw_utils_longDateFormat" href="Utils#wiki-dw_utils_longDateFormat">#</a> dw.utils.<b>longDateFormat</b>()

DEPRECATED: use [column.type.formatter](Column-Types#type_formatter) instead. Returns a function for formatting dates. 

<a name="dw_utils_columnNameColumn" href="Utils#wiki-dw_utils_columnNameColumn">#</a> dw.utils.<b>columnNameColumn</b>(<i>columns</i>)

Returns a new 'virtual' text column that contains all the names of the given *columns* as values.

<a name="dw_utils_name" href="Utils#wiki-dw_utils_name">#</a> dw.utils.<b>name</b>(<i>object</i>)

Returns the name of a given *object*, which is either the result of ``object.name()``, ``object.name`` or the object itself.

<a name="dw_utils_getMaxChartHeight" href="Utils#wiki-dw_utils_getMaxChartHeight">#</a> dw.utils.<b>getMaxChartHeight</b>(<i>element</i>)

Computes the maximum chart height.