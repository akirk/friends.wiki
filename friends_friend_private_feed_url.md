## Auto-generated Example

```php
add_filter(
   'friends_friend_private_feed_url',
    function(
        $feed_url,
        $friend_user
    ) {
        // Your code here.
        return $feed_url;
    },
    10,
    2
);
```

## Parameters

- `$feed_url` Other variable names: `$comments_url`
- `$friend_user`

## Files

- [includes/class-user-feed.php:100](https://github.com/akirk/friends/blob/main/includes/class-user-feed.php#L100)
```php
apply_filters( 'friends_friend_private_feed_url', $feed_url, $friend_user )
```

- [feed-parsers/class-feed-parser-simplepie.php:448](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-simplepie.php#L448)
```php
apply_filters( 'friends_friend_private_feed_url', $comments_url, $friend_user )
```



[← All Hooks](Hooks)
