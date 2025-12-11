
Action to add content at the top of the feed edit section.

## Auto-generated Example

```php
add_action(
   'friends_edit_feed_content_top',
    function(
        Friends\User_Feed $feed,
        int $term_id,
        string $parser
    ) {
        // Your code here.
    },
    10,
    3
);
```

## Parameters

- *`Friends\User_Feed`* `$feed` The feed being edited.
- *`int`* `$term_id` The term ID of the feed.
- *`string`* `$parser` The parser slug.

## Files

- [templates/admin/edit-feeds.php:65](https://github.com/akirk/friends/blob/main/templates/admin/edit-feeds.php#L65)
```php
do_action( 'friends_edit_feed_content_top', $feed, $term_id, $parser_slug )
```



[← All Hooks](Hooks)
