## Auto-generated Example

```php
add_filter(
    'friends_parser_confidence',
    function (
        $confidence,
        $slug,
        string $link_url,
        $feed
    ) {
        // Your code here
        return $confidence;
    },
    10,
    4
);
```

## Parameters

- `$confidence`
- `$slug`
- *`string`* `$link_url` Other variable names: `$url`
- `$feed`

## Files

- [includes/class-feed.php:903](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L903)
```php
apply_filters( 'friends_parser_confidence', $confidence, $slug, $link_url, $feed )
```

- [includes/class-feed.php:923](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L923)
```php
apply_filters( 'friends_parser_confidence', $confidence, $slug, $url, $feed )
```



[Hooks](Hooks)
