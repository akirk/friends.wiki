## Auto-generated Example

```php
add_action(
   'notify_friend_message_received',
    function(
        $friend_user,
        $message,
        $subject,
        $get_rest_url,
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
- `$get_rest_url` Other variable names: `$actor_url`
- `$remote_url`
- `$reply_to`

## Files

- [includes/class-messages.php:239](https://github.com/akirk/friends/blob/main/includes/class-messages.php#L239)
```php
do_action( 'notify_friend_message_received', $friend_user, $message, $subject, $friend_user->get_rest_url(), $remote_url, $reply_to )
```

- [feed-parsers/class-feed-parser-activitypub.php:770](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L770)
```php
do_action( 'notify_friend_message_received', $friend_user, $message, $subject, $actor_url, $remote_url, $reply_to )
```



[← All Hooks](Hooks)
