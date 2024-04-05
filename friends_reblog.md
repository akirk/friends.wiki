```php
add_filter(
    'friends_reblog',
    function (
        Friends\int|null $reblog_post_id,
        Friends\WP_Post 
    ) {
        // Your code here
        return $reblog_post_id;
    },
    10,
    2
);
```

Reblogs a post

## Parameters

- *`Friends\int|null`* `$reblog_post_id` The post ID of the reblogged post. Default null.
- *`Friends\WP_Post`* `` $post           The post object.

## Files

- [includes/class-frontend.php:326](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L326)
- [feed-parsers/class-feed-parser-activitypub.php:1801](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1801)


[Hooks](Hooks)
