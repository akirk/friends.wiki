## Auto-generated Example

```php
add_filter(
   'friends_rewrite_incoming_url',
    function(
        'https://'.$friend_url,
        $friend_url,
        $parsed_url = null
    ) {
        // Your code here.
        return 'https://'.$friend_url;
    },
    10,
    2
);
```

## Parameters

- `'https://'.$friend_url` Other variable names: `$https_ltrim`, `$url`
- `$friend_url` Other variable names: `$url`
- `$parsed_url`

## Files

- [includes/class-admin.php:817](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L817)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $friend_url, $friend_url )
```

- [includes/class-admin.php:1165](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1165)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . ltrim( $friend_url, '/' ), $friend_url, $parsed_url )
```

- [includes/class-admin.php:1859](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1859)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $feed['url'], $feed['url'] )
```

- [includes/class-admin.php:1880](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1880)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $feed['url'], $feed['url'] )
```



[← All Hooks](Hooks)
