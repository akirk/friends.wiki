### Generic Example

```php
add_action(
    'friends_feed_list_item',
    function (
        $feed,
        $term_id
    ) {
        // Your code here
    },
    10,
    2
);
```

## Parameters

- `$feed` Other examples: `$array`
- `$term_id` Other examples: `'new'`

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
