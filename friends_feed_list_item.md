### Auto-generated Example

```php
add_action(
    'friends_feed_list_item',
    function (
        array $feed,
        string $term_id
    ) {
        // Your code here
    },
    10,
    2
);
```

## Parameters

- *`array`* `$feed` Other variable names: `$array`
- *`string`* `$term_id` Other variable names: `$new`

## Files

- [templates/admin/edit-feeds.php:90](https://github.com/akirk/friends/blob/main/templates/admin/edit-feeds.php#L90)
```php
do_action( 'friends_feed_list_item', $feed, $term_id )
```

- [templates/admin/edit-feeds.php:143](https://github.com/akirk/friends/blob/main/templates/admin/edit-feeds.php#L143)
```php
do_action( 'friends_feed_list_item', isset( $feed ) ? $feed : array(), 'new' )
```



[Hooks](Hooks)
