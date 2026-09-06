## Auto-generated Example

```php
add_action(
   'friends_process_feed_item_submit',
    function(
        $new_feed,
        $feed
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- `$new_feed` Other variable names: `$user_feed`
- `$feed`

## Files

- [includes/class-admin.php:2193](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2193)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```

- [includes/class-admin.php:2232](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2232)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```

- [includes/class-admin.php:2263](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2263)
```php
do_action( 'friends_process_feed_item_submit', $user_feed, $feed )
```

- [feed-parsers/class-feed-parser-activitypub.php:3581](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L3581)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```



[← All Hooks](Hooks)
