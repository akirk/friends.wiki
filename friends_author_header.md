## Auto-generated Example

```php
add_action(
   'friends_author_header',
    function(
        $friend_user,
        $args
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- `$friend_user`
- `$args`

## Files

- [templates/frontend/author-header.php:286](https://github.com/akirk/friends/blob/main/templates/frontend/author-header.php#L286)
```php
do_action( 'friends_author_header', $args['friend_user'], $args )
```



[← All Hooks](Hooks)
