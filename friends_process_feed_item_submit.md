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

- [includes/class-admin.php:2177](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2177)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```

- [includes/class-admin.php:2216](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2216)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```

- [includes/class-admin.php:2247](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2247)
```php
do_action( 'friends_process_feed_item_submit', $user_feed, $feed )
```

- [feed-parsers/class-feed-parser-activitypub.php:2884](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L2884)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```



[← All Hooks](Hooks)
