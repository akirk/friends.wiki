## Auto-generated Example

```php
add_action(
   'friends_link_preview_failed',
    function(
        string $url,
        $preview,
        $post
    ) {
        // Your code here.
    },
    10,
    3
);
```

## Parameters

- *`string`* `$url`
- `$preview`
- `$post`

## Files

- [includes/class-link-preview.php:216](https://github.com/akirk/friends/blob/main/includes/class-link-preview.php#L216)
```php
do_action( 'friends_link_preview_failed', $url, $preview, $post )
```



[← All Hooks](Hooks)
