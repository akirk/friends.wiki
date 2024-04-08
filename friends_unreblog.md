### Generic Example

```php
add_filter(
    'friends_unreblog',
    function (
        Friends\null $null,
        $post_id
    ) {
        // Your code here
        return $null;
    },
    10,
    2
);
```

## Parameters

- *`Friends\null`* `$null`
- `$post_id`

## Files

- [feed-parsers/class-feed-parser-activitypub.php:1805](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1805)
```php
apply_filters( 'friends_unreblog', null, $post_id )
```



[Hooks](Hooks)
