
Allows modifying the avatar for a post.

## Auto-generated Example

```php
add_filter(
   'friends_author_avatar_url',
    function(
        string $avatar,
        string $friend_user,
        int $post_id
    ) {
        // Your code here.
        return $avatar;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$avatar` The avatar.
- *`string`* `$friend_user` The friend user if any.
- *`int`* `$post_id` The post ID.

## Files

- [templates/admin/dashboard-widget.php:20](https://github.com/akirk/friends/blob/main/templates/admin/dashboard-widget.php#L20)
```php
apply_filters( 'friends_author_avatar_url', $avatar, $friend_user, $_post->ID )
```

- [templates/frontend/parts/header-status.php:46](https://github.com/akirk/friends/blob/main/templates/frontend/parts/header-status.php#L46)
```php
apply_filters( 'friends_author_avatar_url', $avatar, $friend_user, get_the_id() )
```

- [templates/frontend/parts/header.php:46](https://github.com/akirk/friends/blob/main/templates/frontend/parts/header.php#L46)
```php
apply_filters( 'friends_author_avatar_url', $avatar, $friend_user, get_the_id() )
```



[← All Hooks](Hooks)
