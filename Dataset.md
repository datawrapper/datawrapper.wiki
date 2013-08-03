> [Wiki](Home) ▸ [[JavaScript-API-Reference]] ▸ **Dataset**

**Dataset** is the base class for datasets in Datawrapper. A dataset basically contains of a set of [columns](Column) and provides a few convenient functions.

Datasets are usually constructed by a [data source](Data source).

```javascript
datasource.dataset().done(function(dataset) {
    console.log(dataset.columns());
});
```

<a name="dw_dataset" href="Dataset#wiki-dw_dataset">#</a> dw.<b>dataset</b>(<i>columns</i>, <i>options</i>)

### Operating on datasets

<a name="dataset_config" href="Dataset#wiki-dataset_config">#</a> dataset.<b>config</b>(<i>config</i>)

Called without arguments this function returns the current dataset configuration, otherwise it will set a new configuration. The config object can specify the output format for each column, overwrite the auto-detected column type and store data changes.

Sample configuration:

```json
{
   "force-type": {
       "population": "number"
   },
   "output-format": {
        "population": {
            "prepend": "",
            "append": "€",
            ""
        }
   },
   "data-changes": [
       {
           "column": "population",
           "row": 23,
           "old-value": 12145,
           "new-value": 12345
       }
   ]
}
```

<a name="dataset_columns" href="Dataset#wiki-dataset_columns">#</a> dataset.<b>columns</b>()

Returns an array of all [columns](Column) in the dataset.

<a name="dataset_column" href="Dataset#wiki-dataset_column">#</a> dataset.<b>column</b>(<i>index_or_name</i>)

Returns the column with the specified *index*. If instead of a Number a string is given, the column with the specified name is returned instead.

<a name="dataset_numColumns" href="Dataset#wiki-dataset_numColumns">#</a> dataset.<b>numColumns</b>()

Returns the number of columns.

<a name="dataset_numRows" href="Dataset#wiki-dataset_numRows">#</a> dataset.<b>numRows</b>()

Returns the number of rows of the first column.

<a name="dataset_eachColumn" href="Dataset#wiki-dataset_eachColumn">#</a> dataset.<b>eachColumn</b>(func)

Applies a function over all columns values. This invokes a loop over all columns and calls *func* with the arguments *column* and *index*.