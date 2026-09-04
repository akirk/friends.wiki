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

- [feed-parsers/class-feed-parser-activitypub.php:1199](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1199)
```php
do_action( 'notify_friend_message_received', $friend_user, $message, $subject, $feed_url, $remote_url, $reply_to )
```

- [feed-parsers/class-feed-parser-activitypub.php:1224](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1224)
```php
do_action( 'notify_friend_message_received', $friend_user, $message, $subject, $user_feed->get_url(), $remote_url, $reply_to )
```



[← All Hooks](Hooks)
