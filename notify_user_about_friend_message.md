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

- [includes/class-notifications.php:323](https://github.com/akirk/friends/blob/main/includes/class-notifications.php#L323)
```php
apply_filters( 'notify_user_about_friend_message', true, $user, $friend_user )
```

- [includes/class-notifications.php:371](https://github.com/akirk/friends/blob/main/includes/class-notifications.php#L371)
```php
apply_filters( 'notify_user_about_friend_message', true, $user )
```



[← All Hooks](Hooks)
