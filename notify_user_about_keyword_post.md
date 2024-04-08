### Generic Example

```php
add_filter(
    'notify_user_about_keyword_post',
    function (
        $notify_user,
        $user
    ) {
        // Your code here
        return $notify_user;
    },
    10,
    2
);
```

## Parameters

- `$notify_user`
- `$user`

## Files

- [includes/class-notifications.php:152](https://github.com/akirk/friends/blob/main/includes/class-notifications.php#L152)


[Hooks](Hooks)
