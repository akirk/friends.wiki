## Auto-generated Example

```php
add_filter(
    'friends_get_activitypub_metadata',
    function (
        array $array,
        $url
    ) {
        // Your code here
        return $array;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$array`
- `$url`

## Files

- [feed-parsers/class-feed-parser-activitypub.php:410](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L410)
```php
apply_filters( 'friends_get_activitypub_metadata', array(), $feed_details['url'] )
```



[Hooks](Hooks)
