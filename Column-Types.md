> [Wiki](Home) ▸ [[JavaScript-API-Reference]] ▸ **Column Types**

Datawrapper 1.5 supports three basic column types: text, numbers and dates. The [column](Column] class is smart enough to automatically detect the type. Therefor it tries to parse all values in each of the column types and counts the number of parsing errors. It will take the column type that produces the fewest parsing errors, up to a tolerance of 10% mis-parsed values. If no column type matches this criteria, the type will fall back to text.

All column types are stored under the namespace **dw.column.types**.

Usually the column type is instantiated by the [column](Column). You can use [column.type()](Column#wiki-column_type) to get a reference to the type class. 

```javascript
var type = column.type(true);
```

### Column type interface

The following interface is implemented by all column types.

<a name="type_name" href="Column-Types#wiki-type_name">#</a> type.<b>name</b>()

Returns the column type name, which is either "text", "number" or "date".

<a name="type_parse" href="Column-Types#wiki-type_parse">#</a> type.<b>parse</b>()

Tries to parse a raw string value into a native data type, e.g. a Number or Date. If parsing fails, the error counter will be incremented and the raw value is returned.

<a name="type_errors" href="Column-Types#wiki-type_errors">#</a> type.<b>errors</b>()

Returns the number of parsing errors since instantiation of the column type class.

<a name="type_formatter" href="Column-Types#wiki-type_formatter">#</a> type.<b>formatter</b>()

Returns a function that converts parsed values into human-readable formatted strings which are then displayed in charts.

<a name="type_isValid" href="Column-Types#wiki-type_isValid">#</a> type.<b>isValid</b>(<i>str</i>)

Returns true if the given *str*ing can be parsed by the column type.

```javascript
numberType.isValid("123"); // --> true
numberType.isValid(":"); // --> true (interpreted as missing value)
numberType.isValid("foo"); // --> false
```

### Number columns

<a name="dw_column_types_number" href="Column-Types#wiki-dw_column_types_number">#</a> dw.column.types.<b>number</b>(<i>sample</i>)

Instantiates a number column type. The number format is guessed from the values provided in the *samples* list. The format detection checks all sample values against a set of regular expressions and finally picks the one where the most numbers match the format. The number formats include different local number formats such as ``1,234.56`` or ``1 234,56``.

A special feature of number columns is that is doesn't count missing values as parsing errors. Currently the following strings are interpreted as such: ``na``, ``n/a``, ``-``, ``:``, and empty strings.

### Date columns

<a name="dw_column_types_date" href="Column-Types#wiki-dw_column_types_date">#</a> dw.column.types.<b>date</b>(<i>sample</i>)

Instantiates a date column type. The date format is guessed from the sample.

Date columns try to to parse the values as dates. A couple of different date formats are tested, so that any of the following formats are recognized:

Name | Pattern | Examples
-----|---------|---------
Full year | **YYYY** | *1955*, *2013*
Half year | **YYYY-H** | *2001 H1*, *1984-H2*
 | **H-YYYY** |  *H1/1999*
Quarter year | **YYYY-Q** | *2002Q1*, *2002/Q2*
 | **Q-YYYY** |  *Q3-2002*, *Q4/2004*
Month | **YYYY-M** | *2013-1*, *2013/02*, *2013 3*
 | **M-YYYY** | *11-2004*, *12 2004*
ISO week | **YYYY-W** | *2013-W37*, *2013W38*, *2013 w39*
ISO weekday | **YYYY-W-d** | *2013-W37-3*, *2013W37 4*, *2013W375*
Full date (ISO) | **YYYY-MM-DD** | *1999-11-29*, *1999/11/29*
Full date (US) | **MM/DD/YYYY** | *11/29/1999*, *11-30-1999*
Full date (EU) | **DD.MM.YYYY** | *29.11.1999*, *30-11-1999*
Full time | **YYYY-MM-DD H:M:S** | *1999-11-29 12:00*, *1999-11-29 12:00:12*

Note that parsing dates is sometimes ambiguous. For instance, the date 3/4/2012 can either be the third of April (EU) or the fourth of March (US). To avoid confusion you should try to convert your dates to the [ISO date format](http://xkcd.com/1179/).

### Text columns

<a name="dw_column_types_text" href="Column-Types#wiki-dw_column_types_text">#</a> dw.column.types.<b>text</b>()

Instantiates a text column type, which is the least interesting of all types. In text columns, [parse()](#type_parse) will always return the raw value, and [errors()](#type_errors) will always return 0.