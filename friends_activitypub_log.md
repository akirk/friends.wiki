
Receive debug messages from the ActivityPub feed parser.

## Auto-generated Example

```php
add_action(
    'friends_activitypub_log',
    function (
        $message,
        $objects
    ) {
        // Your code here
    },
    10,
    2
);
```

## Parameters

- `$message`
- `$objects`

## Files

- [feed-parsers/class-feed-parser-activitypub.php:433](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L433)
```php
do_action( 'friends_activitypub_log', $message, $objects )
```



[Hooks](Hooks)
