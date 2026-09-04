
Filters the URL a link preview will be fetched for.

Return false to not show a link preview for this post.

## Auto-generated Example

```php
add_filter(
   'friends_link_preview_url',
    function(
        string $url,
        WP_Post $post
    ) {
        // Your code here.
        return $url;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$url` The url.
- *`WP_Post`* `$post` The post.

## Files

- [includes/class-link-preview.php:293](https://github.com/akirk/friends/blob/main/includes/class-link-preview.php#L293)
```php
apply_filters( 'friends_link_preview_url', $url, $post )
```



[← All Hooks](Hooks)
