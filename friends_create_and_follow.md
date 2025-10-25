## Auto-generated Example

```php
add_filter(
   'friends_create_and_follow',
    function(
        $ret,
        $user_id
    ) {
        // Your code here.
        return $ret;
    },
    10,
    2
);
```

## Parameters

- `$ret`
- `$user_id`

## Files

- [integrations/class-enable-mastodon-apps.php:31](https://github.com/akirk/friends/blob/main/integrations/class-enable-mastodon-apps.php#L31)
```php
apply_filters( 'friends_create_and_follow', null, $user_id )
```



[← All Hooks](Hooks)
