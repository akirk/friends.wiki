## Auto-generated Example

```php
add_filter(
   'friends_react',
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

- [feed-parsers/class-feed-parser-activitypub.php:1973](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1973)
```php
apply_filters( 'friends_react', null, $post_id, '2b50', $taxonomy_username )
```

- [feed-parsers/class-feed-parser-activitypub.php:3101](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L3101)
```php
apply_filters( 'friends_react', null, $post_id, $reaction )
```

- [includes/class-reactions.php:256](https://github.com/akirk/friends/blob/main/includes/class-reactions.php#L256)
```php
apply_filters( 'friends_react', null, $post_id, $reaction )
```



[← All Hooks](Hooks)
