
This template contains the HTML for the New Friend Post notification e-mail.

## Example

```php
add_filter( 'friends_override_author_name', function( $override_author_name, $author_name, $post_id ) {
    if ( ! $override_author_name ) { // Only override if not already overridden.
        $override_author_name = get_post_meta( $post_id, 'author', true );
    }
    return $override_author_name;
}, 10, 3 );
```

## Parameters

- *`string`* `$override_author_name` The author name to override with.
- *`string`* `$author_name` The author name.
- *`int`* `$post_id` The post ID.

## Files

- [templates/frontend/parts/header-status.php:30](https://github.com/akirk/friends/blob/main/templates/frontend/parts/header-status.php#L30)
```php
apply_filters( 'friends_override_author_name', '', $author_name, get_the_id() )
```

- [templates/frontend/parts/header.php:30](https://github.com/akirk/friends/blob/main/templates/frontend/parts/header.php#L30)
```php
apply_filters( 'friends_override_author_name', '', $author_name, get_the_id() )
```

- [templates/email/keyword-match-post.php:10](https://github.com/akirk/friends/blob/main/templates/email/keyword-match-post.php#L10)
```php
apply_filters( 'friends_override_author_name', '', $args['author']->display_name, $args['post']->ID )
```

- [templates/email/new-friend-post.php:10](https://github.com/akirk/friends/blob/main/templates/email/new-friend-post.php#L10)
```php
apply_filters( 'friends_override_author_name', '', $args['author']->display_name, $args['post']->ID )
```

- [templates/admin/dashboard-widget.php:15](https://github.com/akirk/friends/blob/main/templates/admin/dashboard-widget.php#L15)
```php
apply_filters( 'friends_override_author_name', '', $author_name, $_post->ID )
```

- [includes/class-frontend.php:900](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L900)
```php
apply_filters( 'friends_override_author_name', '', $author_name, $block->context['postId'] )
```



[← All Hooks](Hooks)
