## Auto-generated Example

```php
add_action(
   'notify_unknown_friend_message_received',
    function(
        $sender_name,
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

- `$sender_name`
- `$message`
- `$subject`
- `$actor_url`
- `$remote_url`
- `$reply_to`

## Files

- [feed-parsers/class-feed-parser-activitypub.php:1210](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1210)
```php
do_action( 'notify_unknown_friend_message_received', $sender_name, $message, $subject, $actor_url, $remote_url, $reply_to )
```



[← All Hooks](Hooks)
