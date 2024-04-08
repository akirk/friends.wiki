### Generic Example

```php
add_filter(
    'friends_suggest_user_login',
    function (
        User::get_user_login_for_url($url)|User::get_user_login_for_url($friend_url),
        string $url
    ) {
        // Your code here
        return User::get_user_login_for_url($url)|User::get_user_login_for_url($friend_url);
    },
    10,
    2
);
```

## Parameters

- `User::get_user_login_for_url($url)|User::get_user_login_for_url($friend_url)`
- *`string`* `$url` Other examples: `$friend_url`

## Files

- [includes/class-admin.php:1547](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1547)
```php
apply_filters( 'friends_suggest_user_login', User::get_user_login_for_url( $url ), $url )
```

- [includes/class-admin.php:1721](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1721)
```php
apply_filters( 'friends_suggest_user_login', User::get_user_login_for_url( $friend_url ), $friend_url )
```



[Hooks](Hooks)
