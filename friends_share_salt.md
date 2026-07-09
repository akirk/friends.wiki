
This template contains the content header menu part for an article on /friends/.

## Auto-generated Example

```php
add_filter(
   'friends_share_salt',
    function(
        $wp_salt,
        $page_id = null
    ) {
        // Your code here.
        return $wp_salt;
    }
);
```

## Parameters

- `$wp_salt`
- `$page_id`

## Files

- [includes/class-frontend.php:2224](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L2224)
```php
apply_filters( 'friends_share_salt', wp_salt( 'nonce' ), $page_id )
```

- [templates/frontend/parts/header-menu.php:13](https://github.com/akirk/friends/blob/main/templates/frontend/parts/header-menu.php#L13)
```php
apply_filters( 'friends_share_salt', wp_salt( 'nonce' ) )
```



[← All Hooks](Hooks)
