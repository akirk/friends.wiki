### Generic Example

```php
add_filter(
    'friends_update_feed_details',
    function (
        $available_feeds,
        $link_url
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
- `$link_url`

## Files

- [includes/class-feed.php:913](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L913)


[Hooks](Hooks)
