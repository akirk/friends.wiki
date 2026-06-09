## Auto-generated Example

```php
add_filter(
   'friends_rewrite_incoming_url',
    function(
        string 'https://'.$friend_url,
        string $friend_url,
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

- *`string`* `'https://'.$friend_url` Other variable names: `$https_ltrim`, `'https://'.$url`, `$url`
- *`string`* `$friend_url` Other variable names: `$url`
- `$parsed_url`

## Files

- [includes/class-admin.php:830](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L830)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $friend_url, $friend_url )
```

- [includes/class-admin.php:1178](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1178)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . ltrim( $friend_url, '/' ), $friend_url, $parsed_url )
```

- [includes/class-admin.php:1679](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1679)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $url, $url )
```

- [includes/class-admin.php:1682](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1682)
```php
apply_filters( 'friends_rewrite_incoming_url', $url, $url )
```

- [includes/class-admin.php:2168](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2168)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $feed['url'], $feed['url'] )
```

- [includes/class-admin.php:2189](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2189)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $feed['url'], $feed['url'] )
```

- [includes/class-abilities.php:596](https://github.com/akirk/friends/blob/main/includes/class-abilities.php#L596)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $url, $url )
```



[← All Hooks](Hooks)
