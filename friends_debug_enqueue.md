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

- [includes/class-admin.php:298](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L298)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```

- [includes/class-admin.php:319](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L319)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```

- [includes/class-frontend.php:313](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L313)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```

- [includes/class-frontend.php:330](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L330)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```

- [includes/class-frontend.php:409](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L409)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```



[← All Hooks](Hooks)
