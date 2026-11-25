
Allows modifying the avatar for a post.

## Example

```php
add_filter( 'friends_author_avatar_url', function( $avatar, $friend_user, $post_id ) {
    return get_avatar_url( 'mystery-man' );
}, 10, 3 );
```

## Parameters

- *`string`* `$avatar` The avatar.
- *`string`* `$friend_user` The friend user if any.
- *`int`* `$post_id` The post ID.

## Files

- [templates/frontend/parts/header.php:46](https://github.com/akirk/friends/blob/main/templates/frontend/parts/header.php#L46)
```php
apply_filters( 'friends_author_avatar_url', $avatar, $friend_user, get_the_id() )
```

- [templates/frontend/parts/header-status.php:46](https://github.com/akirk/friends/blob/main/templates/frontend/parts/header-status.php#L46)
```php
apply_filters( 'friends_author_avatar_url', $avatar, $friend_user, get_the_id() )
```

- [templates/admin/dashboard-widget.php:20](https://github.com/akirk/friends/blob/main/templates/admin/dashboard-widget.php#L20)
```php
apply_filters( 'friends_author_avatar_url', $avatar, $friend_user, $_post->ID )
```



[← All Hooks](Hooks)
