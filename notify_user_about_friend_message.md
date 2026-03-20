## Auto-generated Example

```php
add_filter(
   'notify_user_about_friend_message',
    function(
        bool $true,
        $user,
        $friend_user = null
    ) {
        // Your code here.
        return $true;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$true`
- `$user`
- `$friend_user`

## Files

- [includes/class-notifications.php:231](https://github.com/akirk/friends/blob/main/includes/class-notifications.php#L231)
```php
apply_filters( 'notify_user_about_friend_message', true, $user, $friend_user )
```

- [includes/class-notifications.php:279](https://github.com/akirk/friends/blob/main/includes/class-notifications.php#L279)
```php
apply_filters( 'notify_user_about_friend_message', true, $user )
```



[← All Hooks](Hooks)
