
Reblogs a post

### Auto-generated Example

```php
add_filter(
    'friends_reblog',
    function (
        int $reblog_post_id = null,
        WP_Post $post
    ) {
        // Your code here
        return $reblog_post_id;
    },
    10,
    2
);
```

## Parameters

- *`int|null`* `$reblog_post_id` The post ID of the reblogged post. Default null.
- *`WP_Post`* `$post` The post object.

## Files

- [includes/class-frontend.php:326](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L326)
```php
apply_filters( 'friends_reblog', null, $post )
```

- [feed-parsers/class-feed-parser-activitypub.php:1801](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1801)
```php
apply_filters( 'friends_reblog', null, $post_id )
```



[Hooks](Hooks)
