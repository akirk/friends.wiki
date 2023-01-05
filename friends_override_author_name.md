
Allows overriding the authorname for a post.


Example:
```php
add_filter( 'friends_override_author_name', function( $override_author_name, $author_name, $post_id ) {
    return get_post_meta( $post_id, 'author', true );
}, 10, 3 );
```

## Parameters

- string `$override_author_name` The author name to override with.
- string `$author_name` The author name.
- int `$post_id` The post ID.

## Files

- [templates/frontend/parts/header.php:27](https://github.com/akirk/friends/blob/main/templates/frontend/parts/header.php#L27)
- [templates/email/new-friend-post.php:9](https://github.com/akirk/friends/blob/main/templates/email/new-friend-post.php#L9)
- [templates/email/keyword-match-post.php:10](https://github.com/akirk/friends/blob/main/templates/email/keyword-match-post.php#L10)


[Hooks](Hooks)
