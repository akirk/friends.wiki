
Filter the feed title displayed in the feed list.

## Auto-generated Example

```php
add_filter(
   'friends_feed_list_title',
    function(
        string $feed_title,
        Friends\User_Feed $feed,
        string $parser
    ) {
        // Your code here.
        return $feed_title;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$feed_title` The feed title.
- *`Friends\User_Feed`* `$feed` The feed object.
- *`string`* `$parser` The parser slug.

## Files

- [templates/admin/edit-feeds.php:43](https://github.com/akirk/friends/blob/main/templates/admin/edit-feeds.php#L43)
```php
apply_filters( 'friends_feed_list_title', $feed_title, $feed, $parser_slug )
```



[← All Hooks](Hooks)
