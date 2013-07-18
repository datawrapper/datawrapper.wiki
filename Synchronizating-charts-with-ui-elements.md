In order to simplify development of the chart editor we added a very Backbone-like API to the [[Chart]] class.

### Initializing a chart for synchronization

To initialize the synchronization you simply need to call *dw.backend.syncChart*. This will add an event handler to the *onChange* event of the chart and will store any changes to the server via JSON API.

```javascript
dw.backend.syncChart(chart);
```

### Auto-synchronizing UI elements

To synchronize chart attributes with UI elements you can call chart.sync, a function that was added to the chart by the *syncChart* call. Then the current state of the chart attribute will be immediately reflected in the UI, and any following UI changes are being stored in the chart.

```javascript
chart.sync('#my-checkbox', 'metadata.describe.transpose');
```