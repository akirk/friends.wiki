## Auto-generated Example

```php
add_filter(
   'friends_theme_name',
    function(
        $name,
        $slug
    ) {
        // Your code here.
        return $name;
    },
    10,
    2
);
```

## Parameters

- `$name`
- `$slug`

## Files

- [includes/class-frontend.php:1359](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L1359)
```php
apply_filters( 'friends_theme_name', $name, $slug )
```



[← All Hooks](Hooks)
