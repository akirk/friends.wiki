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

- [includes/class-admin.php:2183](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2183)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```

- [includes/class-admin.php:2222](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2222)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```

- [includes/class-admin.php:2253](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2253)
```php
do_action( 'friends_process_feed_item_submit', $user_feed, $feed )
```

- [feed-parsers/class-feed-parser-activitypub.php:3531](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L3531)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```



[← All Hooks](Hooks)
