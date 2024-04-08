### Auto-generated Example

```php
add_filter(
    'notify_keyword_match_post',
    function (
        bool $false,
        $post,
        $keyword_match
    ) {
        // Your code here
        return $false;
    },
    10,
    3
);
```

## Parameters

- *`bool`* `$false`
- `$post`
- `$keyword_match`

## Files

- [includes/class-feed.php:251](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L251)
```php
apply_filters( 'notify_keyword_match_post', false, $post, $keyword_match )
```



[Hooks](Hooks)
