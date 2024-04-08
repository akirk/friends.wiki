
Allow overriding the link for editing friend posts.

By default on the Frontend, a post cannot be edited because $new_link is false.

### Example


```php
add_filter( 'friend_post_edit_link', function( $link, $original_link ) {
    if ( ! $link ) {
         $link = $original_link; // always allow editing.
     }
     return $link;
}, 10, 2 );
```

### Auto-generated Example

```php
add_filter(
    'friend_post_edit_link',
    function (
        $new_link,
        $link
    ) {
        // Your code here
        return $new_link;
    },
    10,
    2
);
```

## Parameters

- `$new_link`
- `$link`

## Files

- [includes/class-frontend.php:943](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L943)
```php
apply_filters( 'friend_post_edit_link', $new_link, $link )
```



[Hooks](Hooks)
