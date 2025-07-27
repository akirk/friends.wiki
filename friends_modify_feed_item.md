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

- [includes/class-feed.php:193](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L193)
```php
apply_filters( 'friends_modify_feed_item', $item, $user_feed, $friend_user, null )
```

- [includes/class-feed.php:621](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L621)
```php
apply_filters( 'friends_modify_feed_item', $item, $user_feed, $friend_user, $post_id )
```

- [feed-parsers/class-feed-parser-simplepie.php:412](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-simplepie.php#L412)
```php
apply_filters( 'friends_modify_feed_item', $item, $user_feed, $friend_user, null )
```



[← All Hooks](Hooks)
