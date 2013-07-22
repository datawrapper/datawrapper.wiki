### Hooks-API

<a name="DatawrapperHooks_register" href="DatawrapperHooks#wiki-DatawrapperHooks_register">#</a> DatawrapperHooks::<b>register</b>(<i>hook_name</i>, <i>hook_function</i>)

Called by the plugins who want the *hook_function* to be executed by the core on certain occasions.

Example plugin that hooks into mail sending process:

```php    
function mymail($to, $subject, $body, $headers) {
   return mail($to, $subject, $body, $headers);
}
DatawrapperHooks::register('send_email', 'mymail');
```

<a name="DatawrapperHooks_execute" href="DatawrapperHooks#wiki-DatawrapperHooks_execute">#</a> DatawrapperHooks::<b>execute</b>(<i>hook_name</i>, <i>args</i>)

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

### Core Hooks

<a name="CHART_AFTER_BODY" href="DatawrapperHooks#wiki-CHART_AFTER_BODY">#</a> DatawrapperHooks::<b>CHART_AFTER_BODY</b>

This hook is executed in the chart template right before the closing body tag. This is the perfect place to add some custom HTML/Javascript to the chart, e.g. for adding your own web analytics code snippet.

<a name="CHART_HTML_HEAD" href="DatawrapperHooks#wiki-CHART_HTML_HEAD">#</a> DatawrapperHooks::<b>CHART_HTML_HEAD</b>
