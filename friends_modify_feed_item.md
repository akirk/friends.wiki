## Auto-generated Example

```php
add_filter(
   'friends_modify_feed_item',
    function(
        $item,
        $user_feed,
        $friend_user,
        $ret
    ) {
        // Your code here.
        return $item;
    },
    10,
    4
);
```

## Parameters

- `$item`
- `$user_feed`
- `$friend_user`
- `$ret` Other variable names: `$post_id`

## Files

- [feed-parsers/class-feed-parser-simplepie.php:480](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-simplepie.php#L480)
```php
apply_filters( 'friends_modify_feed_item', $item, $user_feed, $friend_user, null )
```

- [includes/class-feed.php:183](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L183)
```php
apply_filters( 'friends_modify_feed_item', $item, $user_feed, $friend_user, null )
```

- [includes/class-feed.php:716](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L716)
```php
apply_filters( 'friends_modify_feed_item', $item, $user_feed, $friend_user, $post_id )
```



[← All Hooks](Hooks)
