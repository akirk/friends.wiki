
This template contains the friend editor.

## Auto-generated Example

```php
add_filter(
   'friends_potential_avatars',
    function(
        array $array,
        $friend
    ) {
        // Your code here.
        return $array;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$array`
- `$friend`

## Files

- [templates/admin/edit-friend.php:9](https://github.com/akirk/friends/blob/main/templates/admin/edit-friend.php#L9)
```php
apply_filters( 'friends_potential_avatars', array(), $args['friend'] )
```



[← All Hooks](Hooks)
