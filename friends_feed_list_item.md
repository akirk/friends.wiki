## Auto-generated Example

```php
add_action(
   'friends_feed_list_item',
    function(
        $feed,
        string $term_id
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- `$feed`
- *`string`* `$term_id` Other variable names: `$new`

## Files

- [templates/admin/edit-feeds.php:133](https://github.com/akirk/friends/blob/main/templates/admin/edit-feeds.php#L133)
```php
do_action( 'friends_feed_list_item', $feed, $term_id )
```

- [templates/admin/edit-feeds.php:186](https://github.com/akirk/friends/blob/main/templates/admin/edit-feeds.php#L186)
```php
do_action( 'friends_feed_list_item', isset( $feed ) ? $feed : array(), 'new' )
```



[← All Hooks](Hooks)
