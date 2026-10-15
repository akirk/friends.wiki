
Reblogs a post

## Auto-generated Example

```php
add_filter(
   'friends_reblog',
    function(
        int $reblog_post_id = null,
        WP_Post $post,
        string $draft
    ) {
        // Your code here.
        return null;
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

- [includes/class-frontend.php:1063](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L1063)
```php
apply_filters( 'friends_reblog', null, $post, 'draft' )
```



[← All Hooks](Hooks)
