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

- [feed-parsers/class-feed-parser-activitypub.php:899](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L899)
```php
apply_filters( 'pre_friends_webfinger_resolve', false, $url, $incoming_url )
```



[← All Hooks](Hooks)
