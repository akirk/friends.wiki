### Generic Example

```php
add_filter(
    'friends_early_modify_feed_item',
    function (
        $item,
        $user_feed
    ) {
        // Your code here
        return $item;
    },
    10,
    2
);
```

## Parameters

- `$item`
- `$user_feed`

## Files

- [includes/class-feed.php:545](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L545)


[Hooks](Hooks)
