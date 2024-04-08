### Generic Example

```php
add_filter(
    'friends_modify_feed_item',
    function (
        $item,
        $user_feed,
        $friend_user,
        Friends\null $null
    ) {
        // Your code here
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
- *`Friends\null`* `$null` Other examples: `$post_id`

## Files

- [includes/class-feed.php:174](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L174)
```php
apply_filters( 'friends_modify_feed_item', $item, $user_feed, $friend_user, null )
```

- [includes/class-feed.php:569](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L569)
```php
apply_filters( 'friends_modify_feed_item', $item, $user_feed, $friend_user, $post_id )
```



[Hooks](Hooks)
