## Auto-generated Example

```php
add_filter(
    'friends_message_minimum_cap',
    function (
        string $friend,
        $friend_user
    ) {
        // Your code here
        return $friend;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$friend`
- `$friend_user`

## Files

- [includes/class-messages.php:421](https://github.com/akirk/friends/blob/main/includes/class-messages.php#L421)
```php
apply_filters( 'friends_message_minimum_cap', 'friend', $friend_user )
```



[Hooks](Hooks)
