## Auto-generated Example

```php
add_filter(
   'friends_get_activitypub_metadata',
    function(
        array $array,
        $actor_url
    ) {
        // Your code here.
        return $array;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$array`
- `$actor_url` Other variable names: `$url`

## Files

- [feed-parsers/class-feed-parser-activitypub.php:1198](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1198)
```php
apply_filters( 'friends_get_activitypub_metadata', array(), $actor_url )
```

- [feed-parsers/class-feed-parser-activitypub.php:1379](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1379)
```php
apply_filters( 'friends_get_activitypub_metadata', array(), $feed_details['url'] )
```



[← All Hooks](Hooks)
