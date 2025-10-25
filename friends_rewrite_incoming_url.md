## Auto-generated Example

```php
add_filter(
   'friends_rewrite_incoming_url',
    function(
        $url,
        $url,
        $parsed_url = null
    ) {
        // Your code here.
        return $url;
    },
    10,
    2
);
```

## Parameters

- `$url` Other variable names: `'https://'.$friend_url`, `$https_ltrim`
- `$url` Other variable names: `$friend_url`
- `$parsed_url`

## Files

- [includes/class-admin.php:1474](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1474)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $feed['url'], $feed['url'] )
```

- [includes/class-admin.php:1495](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1495)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $feed['url'], $feed['url'] )
```

- [includes/class-admin.php:1881](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1881)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $friend_url, $friend_url )
```

- [includes/class-admin.php:2273](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2273)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . ltrim( $friend_url, '/' ), $friend_url, $parsed_url )
```



[← All Hooks](Hooks)
