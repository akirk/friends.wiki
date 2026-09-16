## Auto-generated Example

```php
add_filter(
   'notify_about_new_friend_post',
    function(
        bool $true,
        $friend_user,
        $post_id,
        $user_feed,
        $keyword_match
    ) {
        // Your code here.
        return $true;
    },
    10,
    5
);
```

## Parameters

- *`bool`* `$true`
- `$friend_user`
- `$post_id`
- `$user_feed`
- `$keyword_match`

## Files

- [includes/class-feed.php:267](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L267)
```php
apply_filters( 'notify_about_new_friend_post', true, $friend_user, $post_id, $user_feed, $keyword_match )
```



[← All Hooks](Hooks)
