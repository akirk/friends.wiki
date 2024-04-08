### Generic Example

```php
add_filter(
    'feed_item_allow_set_metadata',
    function ( $key ) {
        // Your code here
        return $key;
    }
);
```

## Parameters

- `$key`

## Files

- [feed-parsers/class-feed-item.php:93](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-item.php#L93)


[Hooks](Hooks)
