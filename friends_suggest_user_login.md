## Auto-generated Example

```php
add_filter(
   'friends_suggest_user_login',
    function(
        $user_login_for_url,
        $friend_url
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
- `$friend_url`

## Files

- [includes/class-admin.php:820](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L820)
```php
apply_filters( 'friends_suggest_user_login', User::get_user_login_for_url( $friend_url ), $friend_url )
```



[← All Hooks](Hooks)
