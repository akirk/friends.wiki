## Auto-generated Example

```php
add_action(
   'friends_retrieve_friends_error',
    function(
        $user_feed,
        $error,
        $friend_user
    ) {
        // Your code here.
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

- [includes/class-feed.php:213](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L213)
```php
do_action( 'friends_retrieve_friends_error', $user_feed, $error, $friend_user )
```

- [includes/class-feed.php:223](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L223)
```php
do_action( 'friends_retrieve_friends_error', $user_feed, $items, $friend_user )
```



[← All Hooks](Hooks)
