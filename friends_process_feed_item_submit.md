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

- [includes/class-admin.php:2178](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2178)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```

- [includes/class-admin.php:2217](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2217)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```

- [includes/class-admin.php:2248](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2248)
```php
do_action( 'friends_process_feed_item_submit', $user_feed, $feed )
```

- [feed-parsers/class-feed-parser-activitypub.php:2878](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L2878)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```



[← All Hooks](Hooks)
