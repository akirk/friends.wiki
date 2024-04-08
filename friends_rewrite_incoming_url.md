### Generic Example

```php
add_filter(
    'friends_rewrite_incoming_url',
    function (
        string $url,
        string $url,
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

- *`string`* `$url` Other examples: `'https://'.$friend_url`, `'https://'.ltrim($friend_url,'/')`
- *`string`* `$url` Other examples: `$friend_url`, `$friend_url`
- `$parsed_url`

## Files

- [includes/class-admin.php:1327](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1327)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $feed['url'], $feed['url'] )
```

- [includes/class-admin.php:1348](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1348)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $feed['url'], $feed['url'] )
```

- [includes/class-admin.php:1718](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1718)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $friend_url, $friend_url )
```

- [includes/class-admin.php:2053](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2053)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . ltrim( $friend_url, '/' ), $friend_url, $parsed_url )
```



[Hooks](Hooks)
