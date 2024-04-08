### Generic Example

```php
add_action(
    'friends_retrieve_friends_error',
    function (
        $user_feed,
        $error
    ) {
        // Your code here
    },
    10,
    2
);
```

## Parameters

- `$user_feed`
- `$error`

## Files

- [includes/class-feed.php:204](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L204)
- [includes/class-feed.php:214](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L214)


[Hooks](Hooks)
