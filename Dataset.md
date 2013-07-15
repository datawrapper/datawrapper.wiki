> [Wiki](Home) ▸ [[JavaScript-API-Reference]] ▸ **Dataset**

**Dataset** is the base class for datasets in Datawrapper. A dataset basically contains of a set of [columns](Column) and provides a few convenient functions.

Datasets are usually constructed by a [data source](Data source).

```javascript
datasource.dataset().done(function(dataset) {
    console.log(dataset.columns());
});
```

<a name="dw_dataset" href="Dataset#wiki-dw_dataset">#</a> dw.<b>dataset</b>(<i>columns</i>, <i>options</i>)

## Operating with datasets

<a name="dataset_columns" href="Dataset#wiki-dataset_columns">#</a> dataset.<b>columns</b>()

Returns an array of all [columns](Column) in the dataset.

<a name="dataset_column" href="Dataset#wiki-dataset_column">#</a> dataset.<b>column</b>(<i>index_or_name</i>)

<a name="dataset_numColumns" href="Dataset#wiki-dataset_numColumns">#</a> dataset.<b>numColumns</b>()

<a name="dataset_numRows" href="Dataset#wiki-dataset_numRows">#</a> dataset.<b>numRows</b>()

<a name="dataset_eachColumn" href="Dataset#wiki-dataset_eachColumn">#</a> dataset.<b>eachColumn</b>(func)