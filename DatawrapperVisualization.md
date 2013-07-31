**DatawrapperVisualization** is a part of the PHP-API of Datawrapper. 

<a name="DatawrapperVisualization_register" href="DatawrapperVisualization#wiki-DatawrapperVisualization_register">#</a> DatawrapperVisualization::<b>register</b>(<i>vis_id</i>)


Example plugin that hooks into mail sending process:

```php    
function mymail($to, $subject, $body, $headers) {
   return mail($to, $subject, $body, $headers);
}
DatawrapperHooks::register('send_email', 'mymail');
```

<a name="DatawrapperVisualization_register" href="DatawrapperVisualization#wiki-DatawrapperVisualization_register">#</a> DatawrapperVisualization::<b>register</b>(<i>$vis_id</i>, <i>$attributes</i>)

Called by the core to allow plugins execute their own code. This executes any function that has been registered for a hook.

Example code that sends mail via hook functions:

```php
DatawrapperHooks::execute(
   "send_email",
   "john@example.org",
   "Hello world",
   "Hi John, hope you're fine."
);
```

**Execute a hook in a template (twig file)**

Use the `{{ hook }}` fonction like that:

    {{ hook('hook_name', arg1, arg2) }}

### Core Hooks

<a name="CHART_AFTER_BODY" href="DatawrapperHooks#wiki-CHART_AFTER_BODY">#</a> DatawrapperHooks::<b>CHART_AFTER_BODY</b>
 
This hook is executed in the chart template right before the closing body tag. This is the perfect place to add some custom HTML/Javascript to the chart, e.g. for adding your own web analytics code snippet.

<a name="CHART_HTML_HEAD" href="DatawrapperHooks#wiki-CHART_HTML_HEAD">#</a> DatawrapperHooks::<b>CHART_HTML_HEAD</b>
 
Print something in \<head\> section of a chart

<a name="CORE_AFTER_BODY" href="DatawrapperHooks#wiki-CORE_AFTER_BODY">#</a> DatawrapperHooks::<b>CORE_AFTER_BODY</b>
 
Print something below the Datawrapper HTML body

<a name="PUBLISH_FILES" href="DatawrapperHooks#wiki-PUBLISH_FILES">#</a> DatawrapperHooks::<b>PUBLISH_FILES</b>
 
Publishes a set of files to some CDN (args: files)

<a name="UNPUBLISH_FILES" href="DatawrapperHooks#wiki-UNPUBLISH_FILES">#</a> DatawrapperHooks::<b>UNPUBLISH_FILES</b>
 
Unpublishes (removes) a set of files from some CDN (args: files)

<a name="GET_PUBLISHED_URL" href="DatawrapperHooks#wiki-GET_PUBLISHED_URL">#</a> DatawrapperHooks::<b>GET_PUBLISHED_URL</b>
 
Returns the URL of a published chart (args: chart)

<a name="SEND_EMAIL" href="DatawrapperHooks#wiki-SEND_EMAIL">#</a> DatawrapperHooks::<b>SEND_EMAIL</b>
 
Send an email (args: to, subject, body, headers)

<a name="CRON_DAILY" href="DatawrapperHooks#wiki-CRON_DAILY">#</a> DatawrapperHooks::<b>CRON_DAILY</b>
 
Runs once a day via cronjob

<a name="CRON_HOURLY" href="DatawrapperHooks#wiki-CRON_HOURLY">#</a> DatawrapperHooks::<b>CRON_HOURLY</b>
 
Runs every hour via cronjob

<a name="CRON_HALF_HOURLY" href="DatawrapperHooks#wiki-CRON_HALF_HOURLY">#</a> DatawrapperHooks::<b>CRON_HALF_HOURLY</b>
 
Runs every half hour via cronjob

<a name="CRON_QUARTER_HOURLY" href="DatawrapperHooks#wiki-CRON_QUARTER_HOURLY">#</a> DatawrapperHooks::<b>CRON_QUARTER_HOURLY</b>
 
Runs every 15 minutes via cronjob

<a name="CRON_FIVE_MINUTELY" href="DatawrapperHooks#wiki-CRON_FIVE_MINUTELY">#</a> DatawrapperHooks::<b>CRON_FIVE_MINUTELY</b>
 
Runs every 15 minutes via cronjob

<a name="CRON_MINUTELY" href="DatawrapperHooks#wiki-CRON_MINUTELY">#</a> DatawrapperHooks::<b>CRON_MINUTELY</b>
 
Runs every minute via cronjob

<a name="POST_CHART_PUBLISH" href="DatawrapperHooks#wiki-POST_CHART_PUBLISH">#</a> DatawrapperHooks::<b>POST_CHART_PUBLISH</b>
 
Executed after a chart has been published (args: chart, user)

<a name="GET_CHART_ACTIONS" href="DatawrapperHooks#wiki-GET_CHART_ACTIONS">#</a> DatawrapperHooks::<b>GET_CHART_ACTIONS</b>
 
Returns a list of actions to be displayed in publish step

<a name="PROVIDE_API" href="DatawrapperHooks#wiki-PROVIDE_API">#</a> DatawrapperHooks::<b>PROVIDE_API</b>
 
Providing new api actions

<a name="GET_PLUGIN_ASSETS" href="DatawrapperHooks#wiki-GET_PLUGIN_ASSETS">#</a> DatawrapperHooks::<b>GET_PLUGIN_ASSETS</b>
 
Provide an array of assets which will be available in front view

<a name="GET_DEMO_DATASETS" href="DatawrapperHooks#wiki-GET_DEMO_DATASETS">#</a> DatawrapperHooks::<b>GET_DEMO_DATASETS</b>
 
Provide an array of demo datasets

<a name="VIS_OPTION_CONTROLS" href="DatawrapperHooks#wiki-VIS_OPTION_CONTROLS">#</a> DatawrapperHooks::<b>VIS_OPTION_CONTROLS</b>
 
Provide visualization options