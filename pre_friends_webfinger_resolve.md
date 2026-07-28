## Auto-generated Example

```php
add_filter(
   'pre_friends_webfinger_resolve',
    function(
        bool $false,
        string $url,
        $incoming_url
    ) {
        // Your code here.
        return $false;
    },
    10,
    3
);
```

## Parameters

- *`bool`* `$false`
- *`string`* `$url`
- `$incoming_url`

## Files

- [feed-parsers/class-feed-parser-activitypub.php:1387](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1387)
```php
apply_filters( 'pre_friends_webfinger_resolve', false, $url, $incoming_url )
```



[← All Hooks](Hooks)
