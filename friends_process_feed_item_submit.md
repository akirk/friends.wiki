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

- [includes/class-admin.php:1361](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1361)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```

- [includes/class-admin.php:1400](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1400)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```

- [includes/class-admin.php:1431](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1431)
```php
do_action( 'friends_process_feed_item_submit', $user_feed, $feed )
```

- [feed-parsers/class-feed-parser-activitypub.php:2869](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L2869)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```



[← All Hooks](Hooks)
