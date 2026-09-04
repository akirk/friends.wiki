## Auto-generated Example

```php
add_filter(
   'friends_add_friends_input_placeholder',
    function( string $enter_url ) {
        // Your code here.
        return $enter_url;
    }
);
```

## Parameters

- *`string`* `$enter_url`

## Files

- [includes/class-admin.php:1180](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1180)
```php
apply_filters( 'friends_add_friends_input_placeholder', __( 'Enter URL', 'friends' ) )
```



[← All Hooks](Hooks)
