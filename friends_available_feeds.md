## Auto-generated Example

```php
add_filter(
   'friends_available_feeds',
    function(
        $available_feeds,
        string $url
    ) {
        // Your code here.
        return $available_feeds;
    },
    10,
    2
);
```

## Parameters

- `$available_feeds`
- *`string`* `$url`

## Files

- [includes/class-feed.php:1167](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L1167)
```php
apply_filters( 'friends_available_feeds', $available_feeds, $url )
```



[← All Hooks](Hooks)
