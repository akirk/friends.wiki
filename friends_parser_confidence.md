## Auto-generated Example

```php
add_filter(
   'friends_parser_confidence',
    function(
        $confidence,
        $slug,
        string $link_url,
        $feed
    ) {
        // Your code here.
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

- [includes/class-feed.php:1026](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L1026)
```php
apply_filters( 'friends_parser_confidence', $confidence, $slug, $link_url, $feed )
```

- [includes/class-feed.php:1046](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L1046)
```php
apply_filters( 'friends_parser_confidence', $confidence, $slug, $url, $feed )
```



[← All Hooks](Hooks)
