### Generic Example

```php
add_filter(
    'friends_suggest_display_name',
    function (
        User::get_display_name_for_url($url)|User::get_display_name_for_url($friend_url),
        string $url
    ) {
        // Your code here
        return User::get_display_name_for_url($url)|User::get_display_name_for_url($friend_url);
    },
    10,
    2
);
```

## Parameters

- `User::get_display_name_for_url($url)|User::get_display_name_for_url($friend_url)`
- *`string`* `$url` Other examples: `$friend_url`

## Files

- [includes/class-admin.php:1549](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1549)
```php
apply_filters( 'friends_suggest_display_name', User::get_display_name_for_url( $url ), $url )
```

- [includes/class-admin.php:1722](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1722)
```php
apply_filters( 'friends_suggest_display_name', User::get_display_name_for_url( $friend_url ), $friend_url )
```



[Hooks](Hooks)
