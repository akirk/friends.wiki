### Auto-generated Example

```php
add_filter(
    'notify_user_about_accepted_friend_request',
    function (
        bool $true,
        $user,
        $friend_user
    ) {
        // Your code here
        return $true;
    },
    10,
    3
);
```

## Parameters

- *`bool`* `$true`
- `$user`
- `$friend_user`

## Files

- [includes/class-notifications.php:241](https://github.com/akirk/friends/blob/main/includes/class-notifications.php#L241)
```php
apply_filters( 'notify_user_about_accepted_friend_request', true, $user, $friend_user )
```



[Hooks](Hooks)
