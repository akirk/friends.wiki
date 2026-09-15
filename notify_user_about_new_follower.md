## Auto-generated Example

```php
add_filter(
   'notify_user_about_new_follower',
    function(
        bool $true,
        $user,
        $actor,
        $activitypub_object,
        $follower
    ) {
        // Your code here.
        return $true;
    },
    10,
    5
);
```

## Parameters

- *`bool`* `$true`
- `$user`
- `$actor`
- `$activitypub_object`
- `$follower`

## Files

- [includes/class-notifications.php:428](https://github.com/akirk/friends/blob/main/includes/class-notifications.php#L428)
```php
apply_filters( 'notify_user_about_new_follower', true, $user, $actor, $activitypub_object, $follower )
```



[← All Hooks](Hooks)
