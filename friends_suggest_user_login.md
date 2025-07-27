## Auto-generated Example

```php
add_filter(
   'friends_suggest_user_login',
    function(
        $user_login_for_url,
        string $url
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
- *`string`* `$url` Other variable names: `$friend_url`

## Files

- [includes/class-admin.php:1709](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1709)
```php
apply_filters( 'friends_suggest_user_login', User::get_user_login_for_url( $url ), $url )
```

- [includes/class-admin.php:1883](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1883)
```php
apply_filters( 'friends_suggest_user_login', User::get_user_login_for_url( $friend_url ), $friend_url )
```



[← All Hooks](Hooks)
