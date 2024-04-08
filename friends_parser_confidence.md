### Generic Example

```php
add_filter(
    'friends_parser_confidence',
    function (
        $confidence,
        $slug,
        $link_url,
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
- `$link_url` Other examples: `$url`
- `$feed`

## Files

- [includes/class-feed.php:871](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L871)
```php
apply_filters( 'friends_parser_confidence', $confidence, $slug, $link_url, $feed )
```

- [includes/class-feed.php:892](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L892)
```php
apply_filters( 'friends_parser_confidence', $confidence, $slug, $url, $feed )
```



[Hooks](Hooks)
