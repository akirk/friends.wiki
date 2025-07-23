## Auto-generated Example

```php
add_filter(
    'friends_share_salt',
    function (
        $wp_salt,
        $page_id
    ) {
        // Your code here
        return $wp_salt;
    },
    10,
    2
);
```

## Parameters

- `$wp_salt`
- `$page_id`

## Files

- [includes/class-frontend.php:1393](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L1393)
```php
apply_filters( 'friends_share_salt', wp_salt( 'nonce' ), $page_id )
```

- [templates/frontend/parts/header-menu.php:21](https://github.com/akirk/friends/blob/main/templates/frontend/parts/header-menu.php#L21)
```php
apply_filters( 'friends_share_salt', wp_salt( 'nonce' ) )
```



[Hooks](Hooks)
