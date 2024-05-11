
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

- [includes/class-reactions.php:255](https://github.com/akirk/friends/blob/main/includes/class-reactions.php#L255)
```php
apply_filters( 'friends_react', null, $post_id, $_POST['reaction'] )
```

- [feed-parsers/class-feed-parser-activitypub.php:1056](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1056)
```php
apply_filters( 'friends_react', null, $post_id, '2b50', $taxonomy_username )
```

- [feed-parsers/class-feed-parser-activitypub.php:1847](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1847)
```php
apply_filters( 'friends_react', null, $post_id, $reaction )
```



[Hooks](Hooks)
