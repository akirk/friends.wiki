## Auto-generated Example

```php
add_action(
   'notify_friend_message_received',
    function(
        $friend_user,
        $message,
        $subject,
        $feed_url,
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
- `$feed_url` Other variable names: `$get_url`
- `$remote_url`
- `$reply_to`

## Files

- [feed-parsers/class-feed-parser-activitypub.php:1191](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1191)
```php
do_action( 'notify_friend_message_received', $friend_user, $message, $subject, $feed_url, $remote_url, $reply_to )
```

- [feed-parsers/class-feed-parser-activitypub.php:1218](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1218)
```php
do_action( 'notify_friend_message_received', $friend_user, $message, $subject, $user_feed->get_url(), $remote_url, $reply_to )
```



[← All Hooks](Hooks)
