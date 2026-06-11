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

- [feed-parsers/class-feed-parser-activitypub.php:3142](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L3142)
```php
do_action( 'friends_process_feed_item_submit_error', $new_feed, $feed )
```

- [includes/class-admin.php:2172](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2172)
```php
do_action( 'friends_process_feed_item_submit_error', $new_feed, $feed )
```

- [includes/class-admin.php:2212](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2212)
```php
do_action( 'friends_process_feed_item_submit_error', $new_feed, $feed )
```



[← All Hooks](Hooks)
