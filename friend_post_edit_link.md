
Allow overriding the link for editing friend posts.

By default on the Frontend, a post cannot be edited because $new_link is false.

## Example

```php
add_filter( 'friend_post_edit_link', function( $link, $original_link ) {
    if ( ! $link ) {
         $link = $original_link; // always allow editing.
     }
     return $link;
}, 10, 2 );
```

## Parameters

- `$new_link`
- `$link`

## Files

- [includes/class-frontend.php:1176](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L1176)
```php
apply_filters( 'friend_post_edit_link', $new_link, $link )
```



[← All Hooks](Hooks)
