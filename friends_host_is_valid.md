### Generic Example

```php
add_filter(
    'friends_host_is_valid',
    function (
        Friends\null $null,
        $host
    ) {
        // Your code here
        return $null;
    },
    10,
    2
);
```

## Parameters

- *`Friends\null`* `$null`
- `$host`

## Files

- [includes/class-friends.php:1217](https://github.com/akirk/friends/blob/main/includes/class-friends.php#L1217)
```php
apply_filters( 'friends_host_is_valid', null, $host )
```



[Hooks](Hooks)
