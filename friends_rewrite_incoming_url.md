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

- [includes/class-admin.php:832](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L832)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $friend_url, $friend_url )
```

- [includes/class-admin.php:1180](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1180)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . ltrim( $friend_url, '/' ), $friend_url, $parsed_url )
```

- [includes/class-admin.php:1849](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1849)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $feed['url'], $feed['url'] )
```

- [includes/class-admin.php:1870](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1870)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $feed['url'], $feed['url'] )
```



[← All Hooks](Hooks)
