### Generic Example

```php
add_action(
    'friends_user_feed_activated',
    function ( $new_feed ) {
        // Your code here
    }
);
```

## Parameters

- `$new_feed` Other examples: `$user_feed`, `$new_feed`, `$this`

## Files

- [includes/class-admin.php:1335](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1335)
```php
do_action( 'friends_user_feed_activated', $new_feed )
```

- [includes/class-admin.php:1361](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1361)
```php
do_action( 'friends_user_feed_activated', $new_feed )
```

- [includes/class-admin.php:1400](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1400)
```php
do_action( 'friends_user_feed_activated', $user_feed )
```

- [includes/class-admin.php:1626](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1626)
```php
do_action( 'friends_user_feed_activated', $new_feed )
```

- [includes/class-user-feed.php:517](https://github.com/akirk/friends/blob/main/includes/class-user-feed.php#L517)
```php
do_action( 'friends_user_feed_activated', $this )
```



[Hooks](Hooks)
