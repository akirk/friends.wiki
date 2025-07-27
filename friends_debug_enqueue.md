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

- [includes/class-admin.php:316](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L316)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```

- [includes/class-admin.php:341](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L341)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```

- [includes/class-frontend.php:290](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L290)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```

- [includes/class-frontend.php:305](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L305)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```



[← All Hooks](Hooks)
