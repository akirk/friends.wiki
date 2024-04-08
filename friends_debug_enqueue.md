### Auto-generated Example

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

- [includes/class-admin.php:278](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L278)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```

- [includes/class-admin.php:301](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L301)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```

- [includes/class-frontend.php:215](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L215)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```

- [includes/class-frontend.php:238](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L238)
```php
apply_filters( 'friends_debug_enqueue', $version, $handle, dirname( FRIENDS_PLUGIN_FILE ) . '/' . $file )
```



[Hooks](Hooks)
