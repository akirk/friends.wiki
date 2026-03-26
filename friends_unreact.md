## Auto-generated Example

```php
add_filter(
   'friends_unreact',
    function(
        $ret,
        $post_id,
        string $2b50,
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
- *`string`* `$2b50` Other variable names: `$reaction`
- `$taxonomy_username`

## Files

- [feed-parsers/class-feed-parser-activitypub.php:2810](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L2810)
```php
apply_filters( 'friends_unreact', null, $post_id, '2b50', $taxonomy_username )
```

- [feed-parsers/class-feed-parser-activitypub.php:3937](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L3937)
```php
apply_filters( 'friends_unreact', null, $post_id, $reaction )
```

- [includes/class-reactions.php:258](https://github.com/akirk/friends/blob/main/includes/class-reactions.php#L258)
```php
apply_filters( 'friends_unreact', null, $post_id, $reaction )
```



[← All Hooks](Hooks)
