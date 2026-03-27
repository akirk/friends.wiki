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

- [includes/class-feed.php:921](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L921)
```php
apply_filters( 'friends_parser_confidence', $confidence, $slug, $link_url, $feed )
```

- [includes/class-feed.php:941](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L941)
```php
apply_filters( 'friends_parser_confidence', $confidence, $slug, $url, $feed )
```



[← All Hooks](Hooks)
