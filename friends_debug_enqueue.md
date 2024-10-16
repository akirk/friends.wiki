## Auto-generated Example

```php
add_filter(
    'friends_debug_enqueue',
    function (
        $version,
        $handle,
        dirname(FRIENDS_PLUGIN_FILE).'/'.$file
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
- `dirname(FRIENDS_PLUGIN_FILE).'/'.$file`

## Files

- [includes/class-admin.php:287](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L287)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```

- [includes/class-admin.php:310](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L310)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```

- [includes/class-frontend.php:229](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L229)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```

- [includes/class-frontend.php:255](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L255)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```



[Hooks](Hooks)
