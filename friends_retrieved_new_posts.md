### Generic Example

```php
add_action(
    'friends_retrieved_new_posts',
    function (
        $user_feed,
        $new_posts
    ) {
        // Your code here
    },
    10,
    2
);
```

## Parameters

- `$user_feed`
- `$new_posts`

## Files

- [includes/class-feed.php:691](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L691)


[Hooks](Hooks)
