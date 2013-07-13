Datawrapper 2.0 supports three basic column types: text, numbers and dates.

### Text columns

In text columns, column.val() always returns a string with the raw value. Text columns cannot be assigned to quantitative [axes](Axes) in visualizations.

### Number columns

In **number columns**, the values are tried to be parsed as numbers. Different local number formats such as ``1,234.56`` or ``1 234,56`` are tested against a random sample of the column data. The format with the highest number of matches is used to parse the raw values as numbers.

A special feature of number columns is that is doesn't count 'n/a strings' as parsing errors. Currently the following strings are interpreted as missing values: *"na"*, *"n/a"*, *"-"*, *":"*, *""*.

### Date columns