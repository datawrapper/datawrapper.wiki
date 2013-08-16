> [Wiki](Home) ▸ [[JavaScript-API-Reference]] ▸ **Data Sources**

All data sources are stored under the namespace dw.**datasource**.

### Delimited texts

Right now this is the only implemented data source.

<a name="delimited" href="Data-Sources#wiki-delimited">#</a> dw.datasource.<b>delimited</b>(<i>options</i>)

Instantiates a new data source for reading data stored in delimited text format, such as CSV or TSV.

The options define how the 

```javascript
var options = {
   // should the table be transposed before processing?
   transpose: false,

   // should the first row be interpreted as column names?
   firstRowIsHeader: true,

   // the number of rows to skip 
   skipRows: 0
}
```