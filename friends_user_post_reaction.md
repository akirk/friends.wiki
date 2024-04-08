### Auto-generated Example

```php
add_action(
    'friends_user_post_reaction',
    function (
        $post_id,
        self::validate_emoji($reaction),
        $reaction,
        $terms[0]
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
- `$terms[0]`

## Files

- [includes/class-reactions.php:297](https://github.com/akirk/friends/blob/main/includes/class-reactions.php#L297)
```php
do_action( 'friends_user_post_reaction', $post_id, self::validate_emoji( $reaction ), $reaction, $terms[0] )
```



[Hooks](Hooks)
