### Auto-generated Example

```php
add_filter(
    'feed_item_allow_set_metadata',
    function (
        bool $false,
        $key,
        $value,
        $this
    ) {
        // Your code here
        return $false;
    },
    10,
    4
);
```

## Parameters

- *`bool`* `$false`
- `$key`
- `$value`
- `$this`

## Files

- [feed-parsers/class-feed-item.php:93](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-item.php#L93)
```php
apply_filters( 'feed_item_allow_set_metadata', false, $key, $value, $this )
```



[Hooks](Hooks)
