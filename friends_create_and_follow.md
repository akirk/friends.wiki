## Auto-generated Example

```php
add_filter(
    'friends_create_and_follow',
    function (
        $ret,
        $user_id
    ) {
        // Your code here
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

- [feed-parsers/class-feed-parser-activitypub.php:303](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L303)
```php
apply_filters( 'friends_create_and_follow', null, $user_id )
```



[Hooks](Hooks)
