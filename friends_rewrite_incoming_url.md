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

- [includes/class-admin.php:1352](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1352)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $feed['url'], $feed['url'] )
```

- [includes/class-admin.php:1373](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1373)
```php
apply_filters( 'friends_rewrite_incoming_url', 'https://' . $feed['url'], $feed['url'] )
```



[← All Hooks](Hooks)
