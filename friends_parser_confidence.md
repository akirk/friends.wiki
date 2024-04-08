### Generic Example

```php
add_filter(
    'friends_parser_confidence',
    function (
        $confidence,
        $slug
    ) {
        // Your code here
        return $confidence;
    },
    10,
    2
);
```

## Parameters

- `$confidence`
- `$slug`

## Files

- [includes/class-feed.php:871](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L871)
- [includes/class-feed.php:892](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L892)


[Hooks](Hooks)
