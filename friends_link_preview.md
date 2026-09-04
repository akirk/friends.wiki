
Filters the link preview data before it is displayed.

## Auto-generated Example

```php
add_filter(
   'friends_link_preview',
    function(
        array $preview,
        WP_Post $post
    ) {
        // Your code here.
        return $preview;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$preview` The link preview data.
- *`WP_Post`* `$post` The post the preview belongs to.

## Files

- [includes/class-link-preview.php:141](https://github.com/akirk/friends/blob/main/includes/class-link-preview.php#L141)
```php
apply_filters( 'friends_link_preview', $preview, $post )
```



[← All Hooks](Hooks)
