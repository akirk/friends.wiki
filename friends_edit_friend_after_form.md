## Auto-generated Example

```php
add_action(
   'friends_edit_friend_after_form',
    function( $friend ) {
        // Your code here.
    }
);
```

## Parameters

- `$friend`

## Files

- [templates/admin/edit-notifications.php:52](https://github.com/akirk/friends/blob/main/templates/admin/edit-notifications.php#L52)
```php
do_action( 'friends_edit_friend_after_form', $args['friend'] )
```

- [templates/admin/edit-friend.php:124](https://github.com/akirk/friends/blob/main/templates/admin/edit-friend.php#L124)
```php
do_action( 'friends_edit_friend_after_form', $args['friend'] )
```



[← All Hooks](Hooks)
