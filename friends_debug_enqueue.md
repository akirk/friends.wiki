## Auto-generated Example

```php
add_filter(
    'friends_debug_enqueue',
    function (
        $version,
        $handle,
        $dirname_file
    ) {
        // Your code here
        return $version;
    },
    10,
    3
);
```

## Parameters

- `$version`
- `$handle`
- `$dirname_file`

## Files

- [includes/class-admin.php:287](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L287)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```

- [includes/class-admin.php:310](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L310)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```

- [includes/class-frontend.php:279](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L279)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```

- [includes/class-frontend.php:294](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L294)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```



[Hooks](Hooks)
