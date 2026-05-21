## Auto-generated Example

```php
add_filter(
   'friends_comments_content',
    function(
        $content,
        $post_id,
        $friend_user,
        $user_feed
    ) {
        // Your code here.
        return $content;
    },
    10,
    4
);
```

## Parameters

- `$content`
- `$post_id`
- `$friend_user`
- `$user_feed`

## Files

- [includes/class-frontend.php:1473](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L1473)
```php
apply_filters( 'friends_comments_content', $content, $post_id, $friend_user, $user_feed )
```



[← All Hooks](Hooks)
