## Auto-generated Example

```php
add_filter(
   'friends_is_known_activitypub_host',
    function(
        bool $false,
        $host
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
- `$host`

## Files

- [feed-parsers/class-feed-parser-activitypub.php:5351](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L5351)
```php
apply_filters( 'friends_is_known_activitypub_host', false, $host )
```



[← All Hooks](Hooks)
