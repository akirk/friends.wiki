## Auto-generated Example

```php
add_filter(
   'friends_rewrite_mail_html',
    function(
        $post_content,
        $args
    ) {
        // Your code here.
        return $post_content;
    },
    10,
    2
);
```

## Parameters

- `$post_content` Other variable names: `$message`
- `$args`

## Files

- [templates/email/keyword-match-post.php:35](https://github.com/akirk/friends/blob/main/templates/email/keyword-match-post.php#L35)
```php
apply_filters( 'friends_rewrite_mail_html', $args['post']->post_content, $args )
```

- [templates/email/friend-message-received.php:26](https://github.com/akirk/friends/blob/main/templates/email/friend-message-received.php#L26)
```php
apply_filters( 'friends_rewrite_mail_html', $args['message'], $args )
```

- [templates/email/unknown-friend-message-received.php:26](https://github.com/akirk/friends/blob/main/templates/email/unknown-friend-message-received.php#L26)
```php
apply_filters( 'friends_rewrite_mail_html', $args['message'], $args )
```

- [templates/email/new-friend-post.php:27](https://github.com/akirk/friends/blob/main/templates/email/new-friend-post.php#L27)
```php
apply_filters( 'friends_rewrite_mail_html', $args['post']->post_content, $args )
```



[← All Hooks](Hooks)
