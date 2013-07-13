> [Wiki](Home) ▸ [[JavaScript-API-Reference]] ▸ **Column**

**Column** is the base class for data columns (sometimes also called data series) in Datawrapper. A column has a *column type* and stores a list of values as *rows*. Also they support common computations such as calculating the sum and the range of the data it holds.

<a name="dw_column" href="Column#wiki-dw_column">#</a> dw.<b>column</b>(<i>name</i>, <i>rows</i>, <i>type</i>)

Instantiates a new column with the name *name* and the data *rows*. Specifying the *type* is optional, if not provided the type will be guessed. Usually you don't need to instantiate columns yourself as they provided by the [dataset](Dataset).

## Operating on columns

<a name="column_name" href="Column#wiki-column_name">#</a> column.<b>name</b>(<i>name</i>)

If called with no arguments this returns the name of the column. If you provide the *name* argument, it will be set as new column name.

<a name="column_length" href="Column#wiki-column_length">#</a> column.<b>length</b>

Returns the number of rows in the column.

<a name="column_val" href="Column#wiki-column_val">#</a> column.<b>val</b>(<i>index</i>)

Returns the parsed value in row *index*. The value will be parsed by the [column type](Column#column-types) whenever you call this function. To make our lives easier, you can use negative indexes to get values from the end of the rows, e.g. ``column.val(-1)`` for the last value.

<a name="column_each" href="Column#wiki-column_each">#</a> column.<b>each</b>(<i>func</i>)

Applies a function over all parsed values. This invokes a simple for loop over all rows and calls *func* with the arguments *value* and *index*.

<a name="column_type" href="Column#wiki-column_type">#</a> column.<b>type</b>(<i>asObject</i>)

Returns the type of the column. If called without an argument this returns the type as string, which would be either *text*, *number* or *date*. Sometimes you need more details about the type (such as the parsed date format), so you can access the [column type](Column Types) object via ``column.type(true)``.

<a name="column_raw" href="Column#wiki-column_raw">#</a> column.<b>raw</b>()

Returns an array of the raw, unparsed values stored in the column.

<a name="column_range" href="Column#wiki-column_range">#</a> column.<b>range</b>()

Returns an array with the minimum and maximum of all values in the column. Only works for column types that are convertable to numbers (which is true if they implement the toNum() function).

<a name="column_total" href="Column#wiki-column_total">#</a> column.<b>total</b>()

Returns the sum of all values in the column. Only works for column types that are convertable to numbers (which is true if they implement the toNum() function).

<a name="column_filterRows" href="Column#wiki-column_filterRows">#</a> column.<b>filterRows</b>(<i>indexes</i>)

Temporarily removes all rows whose index is not within the array *indexes*. A copy of the original rows is stored for reference. If called without arguments, ``filterRows`` restores the original rows.

## Column Types

Datawrapper 2.0 supports three basic column types: text, numbers and dates.

### Text columns

In text columns, column.val() always returns a string with the raw value. Text columns cannot be assigned to quantitative [axes](Axes) in visualizations.

### Number columns

In **number columns**, the values are tried to be parsed as numbers. Different local number formats such as ``1,234.56`` or ``1 234,56`` are tested against a random sample of the column data. The format with the highest number of matches is used to parse the raw values as numbers.

A special feature of number columns is that is doesn't count 'n/a strings' as parsing errors. Currently the following strings are interpreted as missing values: *"na"*, *"n/a"*, *"-"*, *":"*, *""*.

### Date columns