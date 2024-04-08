### Generic Example

```php
add_filter(
    'friends_unreact',
    function (
        Friends\null $null,
        $post_id,
        $reaction,
        $taxonomy_username
    ) {
        // Your code here
        return $null;
    },
    10,
    4
);
```

## Parameters

- *`Friends\null`* `$null`
- `$post_id`
- `$reaction` Other examples: `'2b50'`, `$reaction`
- `$taxonomy_username`

## Files

- [includes/class-reactions.php:257](https://github.com/akirk/friends/blob/main/includes/class-reactions.php#L257)
```php
apply_filters( 'friends_unreact', null, $post_id, $_POST['reaction'] )
```

- [feed-parsers/class-feed-parser-activitypub.php:1046](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1046)
```php
apply_filters( 'friends_unreact', null, $post_id, '2b50', $taxonomy_username )
```

- [feed-parsers/class-feed-parser-activitypub.php:1797](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1797)
```php
apply_filters( 'friends_unreact', null, $post_id, $reaction )
```



[Hooks](Hooks)
