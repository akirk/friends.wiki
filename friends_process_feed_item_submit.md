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

- [feed-parsers/class-feed-parser-activitypub.php:2869](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L2869)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```

- [includes/class-admin.php:1846](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1846)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```

- [includes/class-admin.php:1885](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1885)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```

- [includes/class-admin.php:1916](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1916)
```php
do_action( 'friends_process_feed_item_submit', $user_feed, $feed )
```



[← All Hooks](Hooks)
