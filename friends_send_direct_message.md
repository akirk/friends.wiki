## Auto-generated Example

```php
add_filter(
   'friends_send_direct_message',
    function(
        $ret,
        $friend_user,
        $to,
        $message,
        $subject,
        $reply_to_post_id
    ) {
        // Your code here.
        return $ret;
    },
    10,
    6
);
```

## Parameters

- `$ret`
- `$friend_user`
- `$to`
- `$message`
- `$subject`
- `$reply_to_post_id`

## Files

- [includes/class-messages.php:476](https://github.com/akirk/friends/blob/main/includes/class-messages.php#L476)
```php
apply_filters( 'friends_send_direct_message', null, $friend_user, $to, $message, $subject, $reply_to_post_id )
```



[← All Hooks](Hooks)
