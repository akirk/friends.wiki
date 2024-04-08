### Auto-generated Example

```php
add_action(
    'notify_new_friend_request',
    function ( newUser($user_id) ) {
        // Your code here
    }
);
```

## Parameters

- `newUser($user_id)`

## Files

- [includes/class-access-control.php:288](https://github.com/akirk/friends/blob/main/includes/class-access-control.php#L288)
```php
do_action( 'notify_new_friend_request', new User( $user_id ) )
```



[Hooks](Hooks)
