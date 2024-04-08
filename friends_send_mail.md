### Generic Example

```php
add_filter(
    'friends_send_mail',
    function ( $to ) {
        // Your code here
        return $to;
    }
);
```

## Parameters

- `$to`

## Files

- [includes/class-notifications.php:357](https://github.com/akirk/friends/blob/main/includes/class-notifications.php#L357)


[Hooks](Hooks)
