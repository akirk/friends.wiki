### Generic Example

```php
add_filter(
    'friends_friend_private_feed_url',
    function (
        $comments_url,
        $friend_user
    ) {
        // Your code here
        return $comments_url;
    },
    10,
    2
);
```

## Parameters

- `$comments_url`
- `$friend_user`

## Files

- [includes/class-frontend.php:690](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L690)
- [includes/class-user-feed.php:95](https://github.com/akirk/friends/blob/main/includes/class-user-feed.php#L95)


[Hooks](Hooks)
