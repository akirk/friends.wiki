
Allows modifying the author URL for a post.

## Auto-generated Example

```php
add_filter(
   'friends_frontend_post_types',
    function(
        string $author_url,
        Friends\User $friend_user = null,
        int $post_id = null
    ) {
        // Your code here.
        return $author_url;
    }
);
```

## Parameters

- *`string`* `$author_url` The author URL.
- *`Friends\User`* `$friend_user` The friend user if any.
- *`int`* `$post_id` The post ID.

## Files

- [feed-parsers/class-feed-parser-activitypub.php:3669](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L3669)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [includes/class-reactions.php:76](https://github.com/akirk/friends/blob/main/includes/class-reactions.php#L76)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [includes/class-frontend.php:913](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L913)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [includes/class-frontend.php:1154](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L1154)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [includes/class-frontend.php:1189](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L1189)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [includes/class-frontend.php:1209](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L1209)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [includes/class-frontend.php:1551](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L1551)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [includes/class-subscription.php:192](https://github.com/akirk/friends/blob/main/includes/class-subscription.php#L192)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [includes/class-subscription.php:265](https://github.com/akirk/friends/blob/main/includes/class-subscription.php#L265)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [includes/class-subscription.php:319](https://github.com/akirk/friends/blob/main/includes/class-subscription.php#L319)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [includes/class-subscription.php:413](https://github.com/akirk/friends/blob/main/includes/class-subscription.php#L413)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [includes/class-subscription.php:517](https://github.com/akirk/friends/blob/main/includes/class-subscription.php#L517)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [includes/class-subscription.php:568](https://github.com/akirk/friends/blob/main/includes/class-subscription.php#L568)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [includes/class-rest.php:623](https://github.com/akirk/friends/blob/main/includes/class-rest.php#L623)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [includes/class-blocks.php:210](https://github.com/akirk/friends/blob/main/includes/class-blocks.php#L210)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [includes/class-friends.php:879](https://github.com/akirk/friends/blob/main/includes/class-friends.php#L879)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [includes/class-friends.php:923](https://github.com/akirk/friends/blob/main/includes/class-friends.php#L923)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [includes/class-friends.php:1043](https://github.com/akirk/friends/blob/main/includes/class-friends.php#L1043)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [includes/class-feed.php:1212](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L1212)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [includes/class-feed.php:1251](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L1251)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [includes/class-admin.php:3672](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L3672)
```php
apply_filters( 'friends_frontend_post_types', array( 'post' ) )
```

- [includes/class-admin.php:3694](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L3694)
```php
apply_filters( 'friends_frontend_post_types', array( 'post' ) )
```

- [includes/class-user.php:696](https://github.com/akirk/friends/blob/main/includes/class-user.php#L696)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [includes/class-user.php:742](https://github.com/akirk/friends/blob/main/includes/class-user.php#L742)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [includes/class-user.php:828](https://github.com/akirk/friends/blob/main/includes/class-user.php#L828)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [includes/class-user.php:886](https://github.com/akirk/friends/blob/main/includes/class-user.php#L886)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [templates/frontend/parts/header-menu.php:20](https://github.com/akirk/friends/blob/main/templates/frontend/parts/header-menu.php#L20)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [templates/frontend/parts/footer.php:10](https://github.com/akirk/friends/blob/main/templates/frontend/parts/footer.php#L10)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [templates/frontend/parts/header-status.php:58](https://github.com/akirk/friends/blob/main/templates/frontend/parts/header-status.php#L58)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [templates/frontend/parts/header-status.php:79](https://github.com/akirk/friends/blob/main/templates/frontend/parts/header-status.php#L79)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [templates/frontend/parts/header.php:57](https://github.com/akirk/friends/blob/main/templates/frontend/parts/header.php#L57)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [templates/frontend/parts/header.php:69](https://github.com/akirk/friends/blob/main/templates/frontend/parts/header.php#L69)
```php
apply_filters( 'friends_frontend_post_types', array() )
```

- [templates/frontend/parts/reactions.php:21](https://github.com/akirk/friends/blob/main/templates/frontend/parts/reactions.php#L21)
```php
apply_filters( 'friends_frontend_post_types', array() )
```



[← All Hooks](Hooks)
