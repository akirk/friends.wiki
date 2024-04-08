### Generic Example

```php
add_filter(
    'friends_unreblog',
    function ( $post_id ) {
        // Your code here
        return $post_id;
    }
);
```

## Parameters

- `$post_id`

## Files

- [feed-parsers/class-feed-parser-activitypub.php:1805](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1805)


[Hooks](Hooks)
