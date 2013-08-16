> [Wiki](Home) ▸ [[JavaScript-API-Reference]] ▸ **Data Sources**

All data sources are stored under the namespace dw.<b>datasource</b>. Right now there is only one datasource  implemented for delimited texts, but others will be added in later versions.

<a name="delimited" href="Data-Sources#wiki-delimited">#</a> dw.datasource.<b>delimited</b>(<i>options</i>)

Instantiates a new data source for reading data stored in delimited text format, such as CSV or TSV.

```javascript
var options = {
   // url of the CSV file
   url: "mydata.csv",
   // alternatively to providing the url, the raw csv data can be passed to:
   csv: "Year\tCountry\tValue\n2010\tUK\t123\n...",
   // should the table be transposed before processing?
   transpose: false,
   // should the first row be interpreted as column names?
   firstRowIsHeader: true,
   // the number of rows to skip 
   skipRows: 0
}
```

<a name="datasource_dataset" href="Data-Sources#wiki-datasource_dataset">#</a> datasource.<b>dataset</b>()

This function returns a [Deferred](http://api.jquery.com/category/deferred-object/) which is resolved as soon the [dataset](Dataset) is loaded and parsed. The dataset itself will be passed as first argument to the *done* callback.

```javascript
var datasource = dw.datasource.delimited(options);
datasource.dataset().done(function(dataset) {
   // ready to do something with the dataset
});
```