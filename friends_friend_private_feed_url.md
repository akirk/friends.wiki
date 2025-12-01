## Auto-generated Example

```php
add_filter(
   'friends_friend_private_feed_url',
    function(
        $comments_url,
        $friend_user
    ) {
        // Your code here.
        return $comments_url;
    },
    10,
    2
);
```

## Parameters

- `$comments_url` Other variable names: `$feed_url`
- `$friend_user`

## Files

- [feed-parsers/class-feed-parser-simplepie.php:435](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-simplepie.php#L435)
```php
apply_filters( 'friends_friend_private_feed_url', $comments_url, $friend_user )
```

- [includes/class-user-feed.php:101](https://github.com/akirk/friends/blob/main/includes/class-user-feed.php#L101)
```php
apply_filters( 'friends_friend_private_feed_url', $feed_url, $friend_user )
```



[← All Hooks](Hooks)
