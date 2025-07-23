
2764 = heart.

## Auto-generated Example

```php
add_filter(
    'friends_react',
    function (
        $ret,
        $post_id,
        string $reaction,
        $taxonomy_username
    ) {
        // Your code here
        return $ret;
    },
    10,
    4
);
```

## Parameters

- `$ret`
- `$post_id`
- *`string`* `$reaction` Other variable names: `$2b50`
- `$taxonomy_username`

## Files

- [includes/class-reactions.php:256](https://github.com/akirk/friends/blob/main/includes/class-reactions.php#L256)
```php
apply_filters( 'friends_react', null, $post_id, $reaction )
```

- [feed-parsers/class-feed-parser-activitypub.php:1505](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1505)
```php
apply_filters( 'friends_react', null, $post_id, '2b50', $taxonomy_username )
```

- [feed-parsers/class-feed-parser-activitypub.php:2519](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L2519)
```php
apply_filters( 'friends_react', null, $post_id, $reaction )
```



[Hooks](Hooks)
