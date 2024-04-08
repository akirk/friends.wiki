### Auto-generated Example

```php
add_action(
    'notify_friend_message_received',
    function (
        $friend_user,
        $message,
        $subject
    ) {
        // Your code here
    },
    10,
    3
);
```

## Parameters

- `$friend_user`
- `$message`
- `$subject`

## Files

- [includes/class-messages.php:174](https://github.com/akirk/friends/blob/main/includes/class-messages.php#L174)
```php
do_action( 'notify_friend_message_received', $friend_user, $message, $subject )
```



[Hooks](Hooks)
