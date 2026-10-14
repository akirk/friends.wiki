## Auto-generated Example

```php
add_filter(
   'friends_update_feed_details',
    function(
        $available_feeds[$link_url],
        $slug
    ) {
        // Your code here.
        return $available_feeds[$link_url];
    },
    10,
    2
);
```

## Parameters

- `$available_feeds[$link_url]`
- `$slug`

## Files

- [includes/class-feed.php:1061](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L1061)
```php
apply_filters( 'friends_update_feed_details', $available_feeds[ $link_url ], $slug )
```



[← All Hooks](Hooks)
