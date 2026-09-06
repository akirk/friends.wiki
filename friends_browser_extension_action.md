
Handles a browser extension inline action.

Return a \WP_REST_Response, \WP_Error, array, or scalar value. Returning null means the action
was not handled.

## Auto-generated Example

```php
add_filter(
   'friends_browser_extension_action',
    function(
        mixed $response,
        string $action,
        WP_REST_Request $request,
        WP_User $current_user,
        array $context
    ) {
        // Your code here.
        return $response;
    },
    10,
    5
);
```

## Parameters

- *`mixed`* `$response` The action response.
- *`string`* `$action` The browser extension action name.
- *`WP_REST_Request`* `$request` The REST request.
- *`WP_User`* `$current_user` The user authenticated by the browser extension key.
- *`array`* `$context` Browser extension request context.

## Files

- [includes/class-rest.php:473](https://github.com/akirk/friends/blob/main/includes/class-rest.php#L473)
```php
apply_filters( 'friends_browser_extension_action', null, $action, $request, $current_user, $context )
```



[← All Hooks](Hooks)
