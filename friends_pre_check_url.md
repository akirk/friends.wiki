### Generic Example

```php
add_filter(
    'friends_pre_check_url',
    function ( Friends\null $null ) {
        // Your code here
        return $null;
    }
);
```

## Parameters

- *`Friends\null`* `$null`

## Files

- [includes/class-friends.php:1211](https://github.com/akirk/friends/blob/main/includes/class-friends.php#L1211)
```php
apply_filters( 'friends_pre_check_url', null )
```



[Hooks](Hooks)
