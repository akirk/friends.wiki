## Auto-generated Example

```php
add_filter(
    'notify_user_about_friend_message',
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

- [includes/class-notifications.php:304](https://github.com/akirk/friends/blob/main/includes/class-notifications.php#L304)
```php
apply_filters( 'notify_user_about_friend_message', true, $user, $friend_user )
```



[Hooks](Hooks)
