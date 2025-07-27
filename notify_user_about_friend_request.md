## Auto-generated Example

```php
add_filter(
   'notify_user_about_friend_request',
    function(
        $notify_user,
        $user,
        $friend_user
    ) {
        // Your code here.
        return $notify_user;
    },
    10,
    3
);
```

## Parameters

- `$notify_user`
- `$user`
- `$friend_user`

## Files

- [includes/class-notifications.php:235](https://github.com/akirk/friends/blob/main/includes/class-notifications.php#L235)
```php
apply_filters( 'notify_user_about_friend_request', $notify_user, $user, $friend_user )
```



[← All Hooks](Hooks)
