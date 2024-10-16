## Auto-generated Example

```php
add_filter(
    'friends_add_friends_input_placeholder',
    function ( string $enter_url ) {
        // Your code here
        return $enter_url;
    }
);
```

## Parameters

- *`string`* `$enter_url`

## Files

- [includes/class-admin.php:2143](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2143)
```php
apply_filters( 'friends_add_friends_input_placeholder', __( 'Enter URL', 'friends' ) )
```



[Hooks](Hooks)
