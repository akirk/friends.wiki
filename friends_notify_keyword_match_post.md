## Auto-generated Example

```php
add_filter(
   'friends_notify_keyword_match_post',
    function(
        bool $false,
        $post,
        $keyword_match
    ) {
        // Your code here.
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

- [includes/class-feed.php:270](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L270)
```php
apply_filters( 'friends_notify_keyword_match_post', false, $post, $keyword_match )
```



[← All Hooks](Hooks)
