
Reblogs a post

## Auto-generated Example

```php
add_filter(
    'friends_reblog',
    function (
        int $reblog_post_id = null,
        WP_Post $post,
        string $draft
    ) {
        // Your code here
        return $reblog_post_id;
    },
    10,
    3
);
```

## Parameters

- *`int|null`* `$reblog_post_id` The post ID of the reblogged post. Default null.
- *`WP_Post`* `$post` The post object.
- *`string`* `$draft`

## Files

- [includes/class-frontend.php:335](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L335)
```php
apply_filters( 'friends_reblog', null, $post, 'draft' )
```



[Hooks](Hooks)
