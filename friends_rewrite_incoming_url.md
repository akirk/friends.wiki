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

- `$url` Other variable names: `'https://'.$friend_url`, `$https_ltrim`
- `$url` Other variable names: `$friend_url`
- `$parsed_url`

## Files

- [includes/class-admin.php:1413](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1413)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $feed['url'], $feed['url'] )
```

- [includes/class-admin.php:1434](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1434)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $feed['url'], $feed['url'] )
```

- [includes/class-admin.php:1820](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1820)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $friend_url, $friend_url )
```

- [includes/class-admin.php:2210](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2210)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . ltrim( $friend_url, '/' ), $friend_url, $parsed_url )
```



[Hooks](Hooks)
