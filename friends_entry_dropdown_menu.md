## Auto-generated Example

```php
add_action(
   'friends_entry_dropdown_menu',
    function(
        $post,
        $item_friend_user
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- `$post`
- `$item_friend_user`

## Files

- [templates/frontend/parts/header-menu.php:39](https://github.com/akirk/friends/blob/main/templates/frontend/parts/header-menu.php#L39)
```php
do_action( 'friends_entry_dropdown_menu', get_post(), $args['item_friend_user'] ?? $args['friend_user'] )
```



[← All Hooks](Hooks)
