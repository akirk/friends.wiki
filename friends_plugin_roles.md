## Auto-generated Example

```php
add_filter(
   'friends_plugin_roles',
    function( array $string_list ) {
        // Your code here.
        return $string_list;
    }
);
```

## Parameters

- *`array`* `$string_list`

## Files

- [includes/class-friends.php:518](https://github.com/akirk/friends/blob/main/includes/class-friends.php#L518)
```php
apply_filters( 'friends_plugin_roles', array( 'friend', 'pending_friend_request', 'friend_request', 'subscription' ) )
```



[← All Hooks](Hooks)
