### Generic Example

```php
add_filter(
    'notify_about_new_friend_post',
    function ( $friend_user ) {
        // Your code here
        return $friend_user;
    }
);
```

## Parameters

- `$friend_user`

## Files

- [includes/class-feed.php:258](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L258)


[Hooks](Hooks)
