### Auto-generated Example

```php
add_action(
    'friends_user_post_undo_reaction',
    function (
        $post_id,
        self::validate_emoji($reaction),
        $reaction,
        $term
    ) {
        // Your code here
    },
    10,
    4
);
```

## Parameters

- `$post_id`
- `self::validate_emoji($reaction)`
- `$reaction`
- `$term`

## Files

- [includes/class-reactions.php:327](https://github.com/akirk/friends/blob/main/includes/class-reactions.php#L327)
```php
do_action( 'friends_user_post_undo_reaction', $post_id, self::validate_emoji( $reaction ), $reaction, $term )
```



[Hooks](Hooks)
