## Auto-generated Example

```php
add_filter(
   'notify_user_about_lost_follower',
    function(
        bool $true,
        $user,
        $actor,
        $follower
    ) {
        // Your code here.
        return $true;
    },
    10,
    4
);
```

## Parameters

- *`bool`* `$true`
- `$user`
- `$actor`
- `$follower`

## Files

- [includes/class-notifications.php:436](https://github.com/akirk/friends/blob/main/includes/class-notifications.php#L436)
```php
apply_filters( 'notify_user_about_lost_follower', true, $user, $actor, $follower )
```



[← All Hooks](Hooks)
