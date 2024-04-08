### Generic Example

```php
add_filter(
    'friends_debug_enqueue',
    function (
        $version,
        $handle
    ) {
        // Your code here
        return $version;
    },
    10,
    2
);
```

## Parameters

- `$version`
- `$handle`

## Files

- [includes/class-admin.php:278](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L278)
- [includes/class-admin.php:301](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L301)
- [includes/class-frontend.php:215](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L215)
- [includes/class-frontend.php:238](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L238)


[Hooks](Hooks)
