
Allows overriding the authorname for a post.


Example:
```php
add_filter( 'friends_override_author_name', function( $override_author_name, $author_name, $post_id ) {
    if ( ! $override_author_name ) { // Only override if not already overridden.
        $override_author_name = get_post_meta( $post_id, 'author', true );
    }
    return $override_author_name;
}, 10, 3 );
```

### Generic Example

```php
add_filter(
    'friends_override_author_name',
    function (
        string $string,
        $author_name,
        $post
    ) {
        // Your code here
        return $string;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$string`
- `$author_name` Other examples: `$author`, `$author`
- `$post` Other examples: `get_the_id()`, `$post`

## Files

- [templates/frontend/parts/header-status.php:30](https://github.com/akirk/friends/blob/main/templates/frontend/parts/header-status.php#L30)
```php
apply_filters( 'friends_override_author_name', '', $author_name, get_the_id() )
```

- [templates/frontend/parts/header.php:30](https://github.com/akirk/friends/blob/main/templates/frontend/parts/header.php#L30)
```php
apply_filters( 'friends_override_author_name', '', $author_name, get_the_id() )
```

- [templates/email/new-friend-post.php:10](https://github.com/akirk/friends/blob/main/templates/email/new-friend-post.php#L10)
```php
apply_filters( 'friends_override_author_name', '', $args['author']->display_name, $args['post']->ID )
```

- [templates/email/keyword-match-post.php:10](https://github.com/akirk/friends/blob/main/templates/email/keyword-match-post.php#L10)
```php
apply_filters( 'friends_override_author_name', '', $args['author']->display_name, $args['post']->ID )
```



[Hooks](Hooks)
