## Auto-generated Example

```php
add_action(
   'notify_friend_message_received',
    function(
        $friend_user,
        $message,
        $subject,
        $actor_url,
        $remote_url,
        $reply_to
    ) {
        // Your code here.
    },
    10,
    6
);
```

## Parameters

- `$friend_user`
- `$message`
- `$subject`
- `$actor_url`
- `$remote_url`
- `$reply_to`

## Files

- [feed-parsers/class-feed-parser-activitypub.php:775](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L775)
```php
do_action( 'notify_friend_message_received', $friend_user, $message, $subject, $actor_url, $remote_url, $reply_to )
```



[← All Hooks](Hooks)
