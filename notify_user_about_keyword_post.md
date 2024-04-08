### Auto-generated Example

```php
add_filter(
    'notify_user_about_keyword_post',
    function (
        $notify_user,
        $user,
        $post,
        $keyword
    ) {
        // Your code here
        return $notify_user;
    },
    10,
    4
);
```

## Parameters

- `$notify_user`
- `$user`
- `$post`
- `$keyword`

## Files

- [includes/class-notifications.php:152](https://github.com/akirk/friends/blob/main/includes/class-notifications.php#L152)
```php
apply_filters( 'notify_user_about_keyword_post', $notify_user, $user, $post, $keyword )
```



[Hooks](Hooks)
