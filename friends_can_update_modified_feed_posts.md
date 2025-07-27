## Auto-generated Example

```php
add_filter(
   'friends_can_update_modified_feed_posts',
    function(
        bool $true,
        $item,
        $user_feed,
        $friend_user,
        $post_id
    ) {
        // Your code here.
        return $true;
    },
    10,
    5
);
```

## Parameters

- *`bool`* `$true`
- `$item`
- `$user_feed`
- `$friend_user`
- `$post_id`

## Files

- [includes/class-feed.php:665](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L665)
```php
apply_filters( 'friends_can_update_modified_feed_posts', true, $item, $user_feed, $friend_user, $post_id )
```



[← All Hooks](Hooks)
