## Auto-generated Example

```php
add_filter(
   'friends_unreact',
    function(
        $ret,
        $post_id,
        string $reaction,
        $taxonomy_username = null
    ) {
        // Your code here.
        return $ret;
    },
    10,
    3
);
```

## Parameters

- `$ret`
- `$post_id`
- *`string`* `$reaction` Other variable names: `$2b50`
- `$taxonomy_username`

## Files

- [includes/class-reactions.php:258](https://github.com/akirk/friends/blob/main/includes/class-reactions.php#L258)
```php
apply_filters( 'friends_unreact', null, $post_id, $reaction )
```

- [feed-parsers/class-feed-parser-activitypub.php:3616](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L3616)
```php
apply_filters( 'friends_unreact', null, $post_id, '2b50', $taxonomy_username )
```

- [feed-parsers/class-feed-parser-activitypub.php:4875](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L4875)
```php
apply_filters( 'friends_unreact', null, $post_id, $reaction )
```



[← All Hooks](Hooks)
