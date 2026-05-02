
Allows plugins to register actions for the Friends browser extension.

Each action is an associative array with:
- `name` (string, required) — label shown in the extension popup.
- `url` (string, required) — target URL; may contain `{current_url}` which the extension substitutes with the current page URL (URL-encoded).
- `method` (string, optional) — if `"POST"`, the extension submits a form instead of opening a link.
- `fields` (object, optional) — for POST actions, key/value pairs of form fields; values may contain `{current_url}` (raw) and `{page_html}` placeholders.
- `category` (string, optional) — groups actions under a named header; actions without a category appear under the default "Actions" header.

## Example

```php
add_filter( 'friends_browser_extension_actions', function ( $actions, $current_user ) {
    $actions[] = array(
        'name' => 'Save to Collection',
        'url'  => home_url( '/collect/?url={current_url}' ),
    );
    return $actions;
}, 10, 2 );
```

## Parameters

- *`array`* `$actions` The array of actions.
- *`WP_User`* `$current_user` The current user.

## Returns

`array` The modified array of actions.

## Files

- [includes/class-rest.php:310](https://github.com/akirk/friends/blob/main/includes/class-rest.php#L310)
```php
apply_filters( 'friends_browser_extension_actions', array(), $current_user )
```



[← All Hooks](Hooks)
