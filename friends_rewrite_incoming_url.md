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

- [includes/class-admin.php:835](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L835)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $friend_url, $friend_url )
```

- [includes/class-admin.php:1183](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1183)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . ltrim( $friend_url, '/' ), $friend_url, $parsed_url )
```

- [includes/class-admin.php:1685](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1685)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $url, $url )
```

- [includes/class-admin.php:1688](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1688)
```php
apply_filters( 'friends_rewrite_incoming_url', $url, $url )
```

- [includes/class-admin.php:2174](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2174)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $feed['url'], $feed['url'] )
```

- [includes/class-admin.php:2195](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L2195)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $feed['url'], $feed['url'] )
```

- [includes/class-abilities.php:596](https://github.com/akirk/friends/blob/main/includes/class-abilities.php#L596)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $url, $url )
```



[← All Hooks](Hooks)
