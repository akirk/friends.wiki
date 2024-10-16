## Auto-generated Example

```php
add_filter(
    'friends_rewrite_incoming_url',
    function (
        $url,
        $url,
        $parsed_url
    ) {
        // Your code here
        return $url;
    },
    10,
    3
);
```

## Parameters

- `$url` Other variable names: `'https://'.$friend_url`, `'https://'.ltrim($friend_url,'/')`
- `$url` Other variable names: `$friend_url`
- `$parsed_url`

## Files

- [includes/class-admin.php:1391](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1391)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $feed['url'], $feed['url'] )
```

- [includes/class-admin.php:1412](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1412)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $feed['url'], $feed['url'] )
```

- [includes/class-admin.php:1798](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1798)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $friend_url, $friend_url )
```

- [includes/class-admin.php:2151](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2151)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . ltrim( $friend_url, '/' ), $friend_url, $parsed_url )
```



[Hooks](Hooks)
