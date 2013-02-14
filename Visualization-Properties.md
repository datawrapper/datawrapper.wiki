This page documents everything that can be configured in the ``meta.json`` descriptors of visualization types in Datawrapper.

## title
The name of the visualization as displayed in Datawrapper UI. Datawrapper expects a dictionary in the format ``{ "language": "title" }``. Hint: if this property is missing, Datawrapper won't display the visualization in the UI, so renaming the property to, say, "_title" is an easy way to temporarily disable a visualiztion.

Example:
```js
"title": {
    "en": "Bar Chart",
    "de": "Balken (horizontal)",
    "fr": "Diagramme à bandes horizontales"
}
```

## version
The version of the visualization. It is very important to increment the version number every time the visualization code changes, because otherwise new charts are going to run on the previous version. The way it works is this: every time a chart is being published (e.g. sent to Amazon S3), the JS code of the involved visualization is packed and stored on S3 under a file name like ``lib/donut-chart-1.2.beta.min.js``. 

Example:
```js
"version": "1.2.2"
```

## extends
