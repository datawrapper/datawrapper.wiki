## Hooks-API
### DatawrapperHooks::register( *hook_name*, *hook_function* )
Called by the plugins who want the *hook_function* to be executed by the core on certain occasions.

Example plugin that hooks into mail sending process:

```php    
function mymail($to, $subject, $body, $headers) {
   return mail($to, $subject, $body, $headers);
}
DatawrapperHooks::register('send_email', 'mymail');
```

### DatawrapperHooks::execute( *hook_name*, *args* )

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

