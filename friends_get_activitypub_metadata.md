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

- [feed-parsers/class-feed-parser-activitypub.php:1159](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1159)
```php
apply_filters( 'friends_get_activitypub_metadata', array(), $actor_url )
```

- [feed-parsers/class-feed-parser-activitypub.php:1336](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1336)
```php
apply_filters( 'friends_get_activitypub_metadata', array(), $feed_details['url'] )
```



[← All Hooks](Hooks)
