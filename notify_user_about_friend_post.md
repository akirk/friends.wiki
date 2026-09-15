## Auto-generated Example

```php
add_filter(
   'notify_user_about_friend_post',
    function(
        $notify_user,
        $user,
        $post,
        $author
    ) {
        // Your code here.
        return $notify_user;
    },
    10,
    4
);
```

## Parameters

- `$notify_user`
- `$user`
- `$post`
- `$author`

## Files

- [includes/class-notifications.php:131](https://github.com/akirk/friends/blob/main/includes/class-notifications.php#L131)
```php
apply_filters( 'notify_user_about_friend_post', $notify_user, $user, $post, $author )
```



[← All Hooks](Hooks)
