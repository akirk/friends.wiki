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

- [feed-parsers/class-feed-parser-activitypub.php:1603](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1603)
```php
do_action( 'friends_user_feed_activated', $new_feed )
```

- [includes/class-user-feed.php:550](https://github.com/akirk/friends/blob/main/includes/class-user-feed.php#L550)
```php
do_action( 'friends_user_feed_activated', $this )
```

- [includes/class-admin.php:1482](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1482)
```php
do_action( 'friends_user_feed_activated', $new_feed )
```

- [includes/class-admin.php:1508](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1508)
```php
do_action( 'friends_user_feed_activated', $new_feed )
```

- [includes/class-admin.php:1547](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1547)
```php
do_action( 'friends_user_feed_activated', $user_feed )
```

- [includes/class-admin.php:1789](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1789)
```php
do_action( 'friends_user_feed_activated', $new_feed )
```



[← All Hooks](Hooks)
