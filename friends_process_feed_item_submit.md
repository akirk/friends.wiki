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

- [feed-parsers/class-feed-parser-activitypub.php:2878](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L2878)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```

- [includes/class-admin.php:1881](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1881)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```

- [includes/class-admin.php:1920](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1920)
```php
do_action( 'friends_process_feed_item_submit', $new_feed, $feed )
```

- [includes/class-admin.php:1951](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1951)
```php
do_action( 'friends_process_feed_item_submit', $user_feed, $feed )
```



[← All Hooks](Hooks)
