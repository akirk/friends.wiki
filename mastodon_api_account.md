## Auto-generated Example

```php
add_filter(
    'mastodon_api_account',
    function (
        $ret,
        $ID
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
- `$ID`

## Files

- [feed-parsers/class-feed-parser-activitypub.php:274](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L274)
```php
apply_filters( 'mastodon_api_account', null, $friend_user->ID )
```



[Hooks](Hooks)
