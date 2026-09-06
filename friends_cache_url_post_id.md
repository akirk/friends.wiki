## Auto-generated Example

```php
add_filter(
   'friends_cache_url_post_id',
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

- [feed-parsers/class-feed-parser-activitypub.php:4053](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L4053)
```php
apply_filters( 'friends_cache_url_post_id', false, $url )
```



[← All Hooks](Hooks)
