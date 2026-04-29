## Auto-generated Example

```php
add_filter(
   'friends_suggest_display_name',
    function(
        $display_name_for_url,
        $friend_url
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
- `$friend_url`

## Files

- [includes/class-admin.php:832](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L832)
```php
apply_filters( 'friends_suggest_display_name', User::get_display_name_for_url( $friend_url ), $friend_url )
```



[← All Hooks](Hooks)
