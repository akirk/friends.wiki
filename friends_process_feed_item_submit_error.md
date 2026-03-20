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

- [includes/class-admin.php:1212](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1212)
```php
do_action( 'friends_process_feed_item_submit_error', $new_feed, $feed )
```

- [includes/class-admin.php:1252](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1252)
```php
do_action( 'friends_process_feed_item_submit_error', $new_feed, $feed )
```

- [feed-parsers/class-feed-parser-activitypub.php:2086](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L2086)
```php
do_action( 'friends_process_feed_item_submit_error', $new_feed, $feed )
```



[← All Hooks](Hooks)
