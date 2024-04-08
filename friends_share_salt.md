### Auto-generated Example

```php
add_filter(
    'friends_share_salt',
    function (
        wp_salt('nonce'),
        $page_id
    ) {
        // Your code here
        return wp_salt('nonce');
    },
    10,
    2
);
```

## Parameters

- `wp_salt('nonce')`
- `$page_id`

## Files

- [includes/class-frontend.php:1166](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L1166)
```php
apply_filters( 'friends_share_salt', wp_salt( 'nonce' ), $page_id )
```

- [templates/frontend/parts/header-menu.php:19](https://github.com/akirk/friends/blob/main/templates/frontend/parts/header-menu.php#L19)
```php
apply_filters( 'friends_share_salt', wp_salt( 'nonce' ) )
```



[Hooks](Hooks)
