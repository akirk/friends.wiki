### Auto-generated Example

```php
add_action(
    'friends_retrieve_friends_error',
    function (
        $user_feed,
        $error,
        $friend_user
    ) {
        // Your code here
    },
    10,
    3
);
```

## Parameters

- `$user_feed`
- `$error` Other variable names: `$items`
- `$friend_user`

## Files

- [includes/class-feed.php:204](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L204)
```php
do_action( 'friends_retrieve_friends_error', $user_feed, $error, $friend_user )
```

- [includes/class-feed.php:214](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L214)
```php
do_action( 'friends_retrieve_friends_error', $user_feed, $items, $friend_user )
```



[Hooks](Hooks)
