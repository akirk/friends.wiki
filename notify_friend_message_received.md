### Generic Example

```php
add_action(
    'notify_friend_message_received',
    function (
        $friend_user,
        $message
    ) {
        // Your code here
    },
    10,
    2
);
```

## Parameters

- `$friend_user`
- `$message`

## Files

- [includes/class-messages.php:174](https://github.com/akirk/friends/blob/main/includes/class-messages.php#L174)


[Hooks](Hooks)
