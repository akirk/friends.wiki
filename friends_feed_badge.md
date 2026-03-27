
Filter the badge displayed for a feed.

## Auto-generated Example

```php
add_filter(
   'friends_feed_badge',
    function(
        array|null,
        Friends\User_Feed $user_feed,
        string $parser
    ) {
        // Your code here.
        return array|null;
    },
    10,
    3
);
```

## Parameters

- `array|null` $badge     The badge array with 'label', 'color', 'title' keys, or null. Other variable names: `$badge`
- *`Friends\User_Feed`* `$user_feed` The user feed.
- *`string`* `$parser` The parser slug.

## Files

- [includes/class-feed.php:1314](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L1314)
```php
apply_filters( 'friends_feed_badge', $badge, $user_feed, $parser_slug )
```



[← All Hooks](Hooks)
