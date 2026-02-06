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

- [feed-parsers/class-feed-parser-activitypub.php:2081](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L2081)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```

- [includes/class-admin.php:1488](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1488)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```

- [includes/class-admin.php:1527](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1527)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```

- [includes/class-admin.php:1558](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1558)
```php
do_action( 'friends_process_feed_item_submit', $user_feed, $feed )
```



[← All Hooks](Hooks)
