### Generic Example

```php
add_filter(
    'friends_message_minimum_cap',
    function ( string $string ) {
        // Your code here
        return $string;
    }
);
```

## Parameters

- *`string`* `$string`

## Files

- [includes/class-messages.php:420](https://github.com/akirk/friends/blob/main/includes/class-messages.php#L420)
```php
apply_filters( 'friends_message_minimum_cap', 'friend' )
```



[Hooks](Hooks)
