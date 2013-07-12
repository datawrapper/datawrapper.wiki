> [Wiki](Home) ▸ [[JavaScript-API-Reference]] ▸ **Column**

The **column** is.

<a name="dw_column" href="Column#wiki-dw_column">#</a> dw.<b>column</b>(<i>name</i>, <i>rows</i>, <i>type</i>)

Instantiates a new column with the name *name* and the data *rows*. Specifying the *type* is optional, if not provided the type will be guessed. Usually you don't need to instantiate columns yourself as they provided by the [dataset](Dataset).

### Operating on columns

<a name="column_name" href="Column#wiki-column_name">#</a> column.<b>name</b>(<i>name</i>)

If called with no arguments this returns the name of the column. If you provide the *name* argument, it will be set as new column name.

<a name="column_length" href="Column#wiki-column_name">#</a> column.<b>length</b>

Returns the number of rows in the column.



