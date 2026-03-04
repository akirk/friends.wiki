## Auto-generated Example

```php
add_filter(
   'friends_debug_enqueue',
    function(
        $version,
        $handle,
        $dirname_file
    ) {
        // Your code here.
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

- [includes/class-admin.php:318](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L318)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```

- [includes/class-admin.php:343](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L343)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```

- [includes/class-frontend.php:291](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L291)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```

- [includes/class-frontend.php:306](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L306)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```



[← All Hooks](Hooks)
