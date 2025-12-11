## Auto-generated Example

```php
add_action(
   'friends_user_feed_activated',
    function( $new_feed ) {
        // Your code here.
    }
);
```

## Parameters

- `$new_feed` Other variable names: `$this`, `$user_feed`

## Files

- [feed-parsers/class-feed-parser-activitypub.php:2027](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L2027)
```php
do_action( 'friends_user_feed_activated', $new_feed )
```

- [includes/class-user-feed.php:611](https://github.com/akirk/friends/blob/main/includes/class-user-feed.php#L611)
```php
do_action( 'friends_user_feed_activated', $this )
```

- [includes/class-admin.php:1487](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1487)
```php
do_action( 'friends_user_feed_activated', $new_feed )
```

- [includes/class-admin.php:1513](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1513)
```php
do_action( 'friends_user_feed_activated', $new_feed )
```

- [includes/class-admin.php:1552](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1552)
```php
do_action( 'friends_user_feed_activated', $user_feed )
```

- [includes/class-admin.php:1794](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1794)
```php
do_action( 'friends_user_feed_activated', $new_feed )
```



[← All Hooks](Hooks)
