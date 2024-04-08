
2764 = heart.

### Generic Example

```php
add_filter(
    'friends_unreact',
    function ( $post_id ) {
        // Your code here
        return $post_id;
    }
);
```

## Parameters

- `$post_id`

## Files

- [includes/class-reactions.php:257](https://github.com/akirk/friends/blob/main/includes/class-reactions.php#L257)
- [feed-parsers/class-feed-parser-activitypub.php:1046](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1046)
- [feed-parsers/class-feed-parser-activitypub.php:1797](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1797)


[Hooks](Hooks)
