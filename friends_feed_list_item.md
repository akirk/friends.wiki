### Generic Example

```php
add_action(
    'friends_feed_list_item',
    function (
        $feed,
        $term_id
    ) {
        // Your code here
    },
    10,
    2
);
```

## Parameters

- `$feed`
- `$term_id`

## Files

- [templates/admin/edit-feeds.php:90](https://github.com/akirk/friends/blob/main/templates/admin/edit-feeds.php#L90)
- [templates/admin/edit-feeds.php:143](https://github.com/akirk/friends/blob/main/templates/admin/edit-feeds.php#L143)


[Hooks](Hooks)
