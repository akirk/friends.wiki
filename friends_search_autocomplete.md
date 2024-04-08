### Auto-generated Example

```php
add_filter(
    'friends_search_autocomplete',
    function (
        $results,
        $q
    ) {
        // Your code here
        return $results;
    },
    10,
    2
);
```

## Parameters

- `$results`
- `$q`

## Files

- [includes/class-frontend.php:625](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L625)
```php
apply_filters( 'friends_search_autocomplete', $results, $q )
```



[Hooks](Hooks)
