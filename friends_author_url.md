
Allows modifying the author URL for a post.

## Auto-generated Example

```php
add_filter(
   'friends_author_url',
    function(
        string $author_url,
        Friends\User $friend_user,
        int $post_id
    ) {
        // Your code here.
        return $author_url;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$author_url` The author URL.
- *`Friends\User`* `$friend_user` The friend user if any.
- *`int`* `$post_id` The post ID.

## Files

- [templates/frontend/parts/header-status.php:55](https://github.com/akirk/friends/blob/main/templates/frontend/parts/header-status.php#L55)
```php
apply_filters( 'friends_author_url', $friend_user->get_local_friends_page_url(), $friend_user, get_the_id() )
```

- [templates/frontend/parts/header.php:55](https://github.com/akirk/friends/blob/main/templates/frontend/parts/header.php#L55)
```php
apply_filters( 'friends_author_url', $friend_user->get_local_friends_page_url(), $friend_user, get_the_id() )
```



[← All Hooks](Hooks)
