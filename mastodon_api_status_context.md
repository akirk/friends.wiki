## Auto-generated Example

```php
add_filter(
   'mastodon_api_status_context',
    function(
        $context,
        $post_id,
        $guid
    ) {
        // Your code here.
        return $context;
    },
    10,
    3
);
```

## Parameters

- `$context`
- `$post_id`
- `$guid`

## Files

- [feed-parsers/class-feed-parser-activitypub.php:3510](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L3510)
```php
apply_filters( 'mastodon_api_status_context', $context, $post_id, $post->guid )
```



[← All Hooks](Hooks)
