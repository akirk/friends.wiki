### Generic Example

```php
add_filter(
    'friends_modify_feed_item',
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

- [includes/class-feed.php:174](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L174)
- [includes/class-feed.php:569](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L569)


[Hooks](Hooks)
