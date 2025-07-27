## Auto-generated Example

```php
add_action(
   'notify_new_friend_request',
    function( $new_user ) {
        // Your code here.
    }
);
```

## Parameters

- `$new_user`

## Files

- [includes/class-access-control.php:302](https://github.com/akirk/friends/blob/main/includes/class-access-control.php#L302)
```php
do_action( 'notify_new_friend_request', new User( $user_id ) )
```



[← All Hooks](Hooks)
