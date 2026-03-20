## Auto-generated Example

```php
add_filter(
   'friends_early_modify_feed_item',
    function(
        $item,
        $user_feed,
        $friend_user
    ) {
        // Your code here.
        return $item;
    },
    10,
    3
);
```

## Parameters

- `$item`
- `$user_feed`
- `$friend_user`

## Files

- [includes/class-feed.php:594](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L594)
```php
apply_filters( 'friends_early_modify_feed_item', $item, $user_feed, $friend_user )
```



[← All Hooks](Hooks)
