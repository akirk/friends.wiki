## Auto-generated Example

```php
add_filter(
   'friends_rewrite_incoming_url',
    function(
        string 'https://'.$url,
        string $url,
        $parsed_url = null
    ) {
        // Your code here.
        return 'https://'.$url;
    },
    10,
    2
);
```

## Parameters

- *`string`* `'https://'.$url` Other variable names: `'https://'.$friend_url`, `$https_ltrim`, `$url`
- *`string`* `$url` Other variable names: `$friend_url`
- `$parsed_url`

## Files

- [includes/class-abilities.php:596](https://github.com/akirk/friends/blob/main/includes/class-abilities.php#L596)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $url, $url )
```

- [includes/class-admin.php:831](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L831)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $friend_url, $friend_url )
```

- [includes/class-admin.php:1179](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1179)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . ltrim( $friend_url, '/' ), $friend_url, $parsed_url )
```

- [includes/class-admin.php:1680](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1680)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $url, $url )
```

- [includes/class-admin.php:1683](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1683)
```php
apply_filters( 'friends_rewrite_incoming_url', $url, $url )
```

- [includes/class-admin.php:2169](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2169)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $feed['url'], $feed['url'] )
```

- [includes/class-admin.php:2190](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2190)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $feed['url'], $feed['url'] )
```



[← All Hooks](Hooks)
