## Auto-generated Example

```php
add_filter(
   'friends_admin_settings_slugs',
    function( array $string_list ) {
        // Your code here.
        return $string_list;
    }
);
```

## Parameters

- *`array`* `$string_list`

## Files

- [includes/class-admin.php:124](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L124)
```php
apply_filters( 'friends_admin_settings_slugs', array( 'friends-settings', 'friends-notification-manager', 'friends-wp-friendships', 'friends-import-export', 'friends-migrations' ) )
```



[← All Hooks](Hooks)
