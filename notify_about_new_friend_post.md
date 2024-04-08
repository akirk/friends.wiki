### Auto-generated Example

```php
add_filter(
    'notify_about_new_friend_post',
    function (
        bool $true,
        $friend_user,
        $post_id,
        $user_feed
    ) {
        // Your code here
        return $true;
    },
    10,
    4
);
```

## Parameters

- *`bool`* `$true`
- `$friend_user`
- `$post_id`
- `$user_feed`

## Files

- [includes/class-feed.php:258](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L258)
```php
apply_filters( 'notify_about_new_friend_post', true, $friend_user, $post_id, $user_feed )
```



[Hooks](Hooks)
