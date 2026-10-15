## Auto-generated Example

```php
add_filter(
   'friends_author_display_name_html',
    function(
        $esc_html,
        $friend_user_display_name,
        $friend_user
    ) {
        // Your code here.
        return $esc_html;
    },
    10,
    3
);
```

## Parameters

- `$esc_html`
- `$friend_user_display_name` Other variable names: `$display_name`, `$author_name`
- `$friend_user` Other variable names: `$author`

## Files

- [templates/frontend/author-header.php:13](https://github.com/akirk/friends/blob/main/templates/frontend/author-header.php#L13)
```php
apply_filters( 'friends_author_display_name_html', esc_html( $args['friend_user']->display_name ), $args['friend_user']->display_name, $args['friend_user'] )
```

- [templates/frontend/parts/header.php:75](https://github.com/akirk/friends/blob/main/templates/frontend/parts/header.php#L75)
```php
apply_filters( 'friends_author_display_name_html', esc_html( $display_name ), $display_name, $friend_user )
```

- [templates/frontend/parts/header-status.php:88](https://github.com/akirk/friends/blob/main/templates/frontend/parts/header-status.php#L88)
```php
apply_filters( 'friends_author_display_name_html', esc_html( $display_name ), $display_name, $friend_user )
```

- [includes/class-blocks.php:1326](https://github.com/akirk/friends/blob/main/includes/class-blocks.php#L1326)
```php
apply_filters( 'friends_author_display_name_html', esc_html( $author->display_name ), $author->display_name, $author )
```

- [includes/class-frontend.php:1024](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L1024)
```php
apply_filters( 'friends_author_display_name_html', esc_html( $author_name ), $author_name, $author )
```



[← All Hooks](Hooks)
