
Filters the post formats for which link previews are shown.

## Auto-generated Example

```php
add_filter(
   'friends_link_preview_post_formats',
    function(
        array $post_formats,
        WP_Post $post
    ) {
        // Your code here.
        return $post_formats;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$post_formats` The post formats.
- *`WP_Post`* `$post` The post.

## Files

- [includes/class-link-preview.php:175](https://github.com/akirk/friends/blob/main/includes/class-link-preview.php#L175)
```php
apply_filters( 'friends_link_preview_post_formats', array( 'standard', 'status', 'link', 'aside' ), $post )
```



[← All Hooks](Hooks)
