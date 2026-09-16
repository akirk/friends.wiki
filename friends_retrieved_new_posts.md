## Auto-generated Example

```php
add_action(
   'friends_retrieved_new_posts',
    function(
        $user_feed,
        $new_post_ids,
        $modified_posts,
        $friend_user
    ) {
        // Your code here.
    },
    10,
    4
);
```

## Parameters

- `$user_feed`
- `$new_post_ids`
- `$modified_posts`
- `$friend_user`

## Files

- [includes/class-feed.php:853](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L853)
```php
do_action( 'friends_retrieved_new_posts', $user_feed, $new_post_ids, $modified_posts, $friend_user )
```



[← All Hooks](Hooks)
