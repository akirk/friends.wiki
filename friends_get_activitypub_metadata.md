### Auto-generated Example

```php
add_filter(
    'friends_get_activitypub_metadata',
    function (
        array $array,
        string $url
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
- *`string`* `$url` Other variable names: `$attributedTo`

## Files

- [feed-parsers/class-feed-parser-activitypub.php:387](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L387)
```php
apply_filters( 'friends_get_activitypub_metadata', array(), $feed_details['url'] )
```

- [feed-parsers/class-feed-parser-activitypub.php:1682](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1682)
```php
apply_filters( 'friends_get_activitypub_metadata', array(), $url )
```

- [feed-parsers/class-feed-parser-activitypub.php:1693](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1693)
```php
apply_filters( 'friends_get_activitypub_metadata', array(), $meta['attributedTo'] )
```



[Hooks](Hooks)
