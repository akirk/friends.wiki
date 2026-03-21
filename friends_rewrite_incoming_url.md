## Auto-generated Example

```php
add_filter(
   'friends_rewrite_incoming_url',
    function(
        $url,
        $url
    ) {
        // Your code here.
        return $url;
    },
    10,
    2
);
```

## Parameters

- `$url`
- `$url`

## Files

- [includes/class-admin.php:1351](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1351)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $feed['url'], $feed['url'] )
```

- [includes/class-admin.php:1372](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1372)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $feed['url'], $feed['url'] )
```



[← All Hooks](Hooks)
