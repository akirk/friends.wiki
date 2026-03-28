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

- [feed-parsers/class-feed-parser-activitypub.php:2865](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L2865)
```php
do_action( 'friends_process_feed_item_submit_error', $new_feed, $feed )
```

- [includes/class-admin.php:1879](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1879)
```php
do_action( 'friends_process_feed_item_submit_error', $new_feed, $feed )
```

- [includes/class-admin.php:1919](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1919)
```php
do_action( 'friends_process_feed_item_submit_error', $new_feed, $feed )
```



[← All Hooks](Hooks)
