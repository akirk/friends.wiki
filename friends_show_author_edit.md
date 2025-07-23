## Auto-generated Example

```php
add_filter(
    'friends_show_author_edit',
    function (
        bool $true,
        $friend_user
    ) {
        // Your code here
        return $true;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$true`
- `$friend_user`

## Files

- [templates/frontend/parts/header-menu.php:40](https://github.com/akirk/friends/blob/main/templates/frontend/parts/header-menu.php#L40)
```php
apply_filters( 'friends_show_author_edit', true, $args['friend_user'] )
```

- [templates/frontend/author-header.php:116](https://github.com/akirk/friends/blob/main/templates/frontend/author-header.php#L116)
```php
apply_filters( 'friends_show_author_edit', true, $args['friend_user'] )
```



[Hooks](Hooks)
