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

- [feed-parsers/class-feed-parser-activitypub.php:1617](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1617)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```

- [includes/class-admin.php:1483](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1483)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```

- [includes/class-admin.php:1522](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1522)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```

- [includes/class-admin.php:1553](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1553)
```php
do_action( 'friends_process_feed_item_submit', $user_feed, $feed )
```



[← All Hooks](Hooks)
