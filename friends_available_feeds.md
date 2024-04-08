### Generic Example

```php
add_filter(
    'friends_available_feeds',
    function (
        $available_feeds,
        $url
    ) {
        // Your code here
        return $available_feeds;
    },
    10,
    2
);
```

## Parameters

- `$available_feeds`
- `$url`

## Files

- [includes/class-feed.php:1006](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L1006)


[Hooks](Hooks)
