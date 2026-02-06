## Auto-generated Example

```php
add_filter(
   'friends_pre_get_user_login_for_url',
    function(
        bool $false,
        string $url
    ) {
        // Your code here.
        return $false;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$false`
- *`string`* `$url`

## Files

- [includes/class-user.php:174](https://github.com/akirk/friends/blob/main/includes/class-user.php#L174)
```php
apply_filters( 'friends_pre_get_user_login_for_url', false, $url )
```



[← All Hooks](Hooks)
