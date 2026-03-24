## Auto-generated Example

```php
add_action(
   'friends_process_feed_item_submit_error',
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

- `$new_feed`
- `$feed`

## Files

- [includes/class-admin.php:1355](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1355)
```php
do_action( 'friends_process_feed_item_submit_error', $new_feed, $feed )
```

- [includes/class-admin.php:1395](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1395)
```php
do_action( 'friends_process_feed_item_submit_error', $new_feed, $feed )
```

- [feed-parsers/class-feed-parser-activitypub.php:2093](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L2093)
```php
do_action( 'friends_process_feed_item_submit_error', $new_feed, $feed )
```



[← All Hooks](Hooks)
