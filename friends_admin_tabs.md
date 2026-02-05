
This template contains the Friends Settings Header.

## Auto-generated Example

```php
add_filter(
   'friends_admin_tabs',
    function( array $string_list ) {
        // Your code here.
        return $string_list;
    }
);
```

## Parameters

- *`array`* `$string_list`

## Files

- [templates/admin/settings-header.php:9](https://github.com/akirk/friends/blob/main/templates/admin/settings-header.php#L9)
```php
apply_filters(
		'friends_admin_tabs',
		array(
			__( 'Welcome', 'friends' )       => 'friends',
			__( 'Settings' )                 => 'friends-settings', // phpcs:ignore WordPress.WP.I18n.MissingArgDomain
			__( 'Friendships', 'friends' )   => 'friends-wp-friendships',
			__( 'Notifications', 'friends' ) => 'friends-notification-manager',
			__( 'Import/Export', 'friends' ) => 'friends-import-export',
		)
	)
```



[← All Hooks](Hooks)
