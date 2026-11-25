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

- [includes/class-abilities.php:269](https://github.com/akirk/friends/blob/main/includes/class-abilities.php#L269)
```php
apply_filters( 'friends_suggest_display_name', User::get_display_name_for_url( $url ), $url )
```

- [includes/class-admin.php:845](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L845)
```php
apply_filters( 'friends_suggest_display_name', User::get_display_name_for_url( $friend_url ), $friend_url )
```

- [includes/class-admin.php:1733](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L1733)
```php
apply_filters( 'friends_suggest_display_name', User::get_display_name_for_url( $url ), $url )
```



[← All Hooks](Hooks)
