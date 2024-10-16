## Auto-generated Example

```php
add_filter(
    'friends_suggest_display_name',
    function (
        User::get_display_name_for_url($url),
        string $url
    ) {
        // Your code here
        return User::get_display_name_for_url($url);
    },
    10,
    2
);
```

## Parameters

- `User::get_display_name_for_url($url)` Other variable names: `User::get_display_name_for_url($friend_url)`
- *`string`* `$url` Other variable names: `$friend_url`

## Files

- [includes/class-admin.php:1629](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1629)
```php
apply_filters( 'friends_suggest_display_name', User::get_display_name_for_url( $url ), $url )
```

- [includes/class-admin.php:1802](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1802)
```php
apply_filters( 'friends_suggest_display_name', User::get_display_name_for_url( $friend_url ), $friend_url )
```



[Hooks](Hooks)
