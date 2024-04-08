### Auto-generated Example

```php
add_filter(
    'friends_rewrite_mail_html',
    function ( $post ) {
        // Your code here
        return $post;
    }
);
```

## Parameters

- `$post` Other variable names: `$message`

## Files

- [templates/email/new-friend-post.php:27](https://github.com/akirk/friends/blob/main/templates/email/new-friend-post.php#L27)
```php
apply_filters( 'friends_rewrite_mail_html', $args['post']->post_content )
```

- [templates/email/keyword-match-post.php:35](https://github.com/akirk/friends/blob/main/templates/email/keyword-match-post.php#L35)
```php
apply_filters( 'friends_rewrite_mail_html', $args['post']->post_content )
```

- [templates/email/friend-message-received.php:26](https://github.com/akirk/friends/blob/main/templates/email/friend-message-received.php#L26)
```php
apply_filters( 'friends_rewrite_mail_html', $args['message'] )
```



[Hooks](Hooks)
