## Auto-generated Example

```php
add_filter(
   'friends_suggest_user_login',
    function(
        $user_login_for_url,
        string $friend_url
    ) {
        // Your code here.
        return $user_login_for_url;
    },
    10,
    2
);
```

## Parameters

- `$user_login_for_url`
- *`string`* `$friend_url` Other variable names: `$url`

## Files

- [includes/class-admin.php:844](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L844)
```php
apply_filters( 'friends_suggest_user_login', User::get_user_login_for_url( $friend_url ), $friend_url )
```

- [includes/class-admin.php:1732](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1732)
```php
apply_filters( 'friends_suggest_user_login', User::get_user_login_for_url( $url ), $url )
```

- [includes/class-abilities.php:247](https://github.com/akirk/friends/blob/main/includes/class-abilities.php#L247)
```php
apply_filters( 'friends_suggest_user_login', User::get_user_login_for_url( $url ), $url )
```



[← All Hooks](Hooks)
