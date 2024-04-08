
Allows changing a reblog post before it gets posted.


Additionally, the array contains the post_format which can also be changed.

### Example

```php
add_filter( 'friends_reblog_pre_insert_post', function( $new_post ) {
    $new_post['post_type'] = 'custom_post_type';
    $new_post['post_format'] = 'aside'; // always set the post_format to aside, regardless of the original post format.
    return $new_post;
} );
```

### Auto-generated Example

```php
add_filter(
    'friends_reblog_pre_insert_post',
    function ( array $new_post ) {
        // Your code here
        return $new_post;
    }
);
```

## Parameters

- *`array`* `$new_post` A post array to be handed to wp_insert_post.

## Files

- [includes/class-frontend.php:410](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L410)
```php
apply_filters( 'friends_reblog_pre_insert_post', $new_post )
```



[Hooks](Hooks)
