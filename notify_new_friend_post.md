## Auto-generated Example

```php
add_action(
   'notify_new_friend_post',
    function(
        $post,
        $user_feed,
        $keyword_match
    ) {
        // Your code here.
    },
    10,
    3
);
```

## Parameters

- `$post`
- `$user_feed`
- `$keyword_match`

## Files

- [includes/class-feed.php:282](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L282)
```php
do_action( 'notify_new_friend_post', $post, $user_feed, $keyword_match )
```



[← All Hooks](Hooks)
