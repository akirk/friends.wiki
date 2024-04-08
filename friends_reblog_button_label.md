### Generic Example

```php
add_filter(
    'friends_reblog_button_label',
    function ( string $string ) {
        // Your code here
        return $string;
    }
);
```

## Parameters

- *`string`* `$string`

## Files

- [includes/class-frontend.php:339](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L339)
```php
apply_filters( 'friends_reblog_button_label', _x( 'Reblog', 'button', 'friends' ) )
```



[Hooks](Hooks)
