## Auto-generated Example

```php
add_filter(
   'friends_suggest_display_name',
    function(
        $display_name_for_url,
        string $url
    ) {
        // Your code here.
        return $display_name_for_url;
    },
    10,
    2
);
```

## Parameters

- `$display_name_for_url`
- *`string`* `$url` Other variable names: `$friend_url`

## Files

- [includes/class-admin.php:1716](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1716)
```php
apply_filters( 'friends_suggest_display_name', User::get_display_name_for_url( $url ), $url )
```

- [includes/class-admin.php:1889](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1889)
```php
apply_filters( 'friends_suggest_display_name', User::get_display_name_for_url( $friend_url ), $friend_url )
```



[← All Hooks](Hooks)
