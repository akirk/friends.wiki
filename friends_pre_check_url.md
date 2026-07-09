## Auto-generated Example

```php
add_filter(
   'friends_pre_check_url',
    function(
        $ret,
        string $url
    ) {
        // Your code here.
        return $ret;
    },
    10,
    2
);
```

## Parameters

- `$ret`
- *`string`* `$url`

## Files

- [includes/class-friends.php:1356](https://github.com/akirk/friends/blob/main/includes/class-friends.php#L1356)
```php
apply_filters( 'friends_pre_check_url', null, $url )
```



[← All Hooks](Hooks)
