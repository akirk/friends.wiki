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

- [feed-parsers/class-feed-parser-activitypub.php:2869](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L2869)
```php
do_action( 'friends_process_feed_item_submit_error', $new_feed, $feed )
```

- [includes/class-admin.php:1863](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1863)
```php
do_action( 'friends_process_feed_item_submit_error', $new_feed, $feed )
```

- [includes/class-admin.php:1903](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1903)
```php
do_action( 'friends_process_feed_item_submit_error', $new_feed, $feed )
```



[← All Hooks](Hooks)
