## Auto-generated Example

```php
add_filter(
    'friends_no_comments_feed_available',
    function (
        string $we_tried_to_load_comments_remotely_but_there_were_no_comments_,
        $post_id,
        $friend_user,
        $user_feed
    ) {
        // Your code here
        return $we_tried_to_load_comments_remotely_but_there_were_no_comments_;
    },
    10,
    4
);
```

## Parameters

- *`string`* `$we_tried_to_load_comments_remotely_but_there_were_no_comments_`
- `$post_id`
- `$friend_user`
- `$user_feed`

## Files

- [includes/class-frontend.php:800](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L800)
```php
apply_filters( 'friends_no_comments_feed_available', __( 'We tried to load comments remotely but there were no comments.', 'friends' ), $post_id, $friend_user, $user_feed )
```



[Hooks](Hooks)
