### Auto-generated Example

```php
add_filter(
    'friends_friend_posts_query_viewable',
    function (
        bool $false,
        isset($pagename_parts[0])?$pagename_parts[0]:false
    ) {
        // Your code here
        return $false;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$false`
- `isset($pagename_parts[0])?$pagename_parts[0]:false`

## Files

- [includes/class-frontend.php:1158](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L1158)
```php
apply_filters( 'friends_friend_posts_query_viewable', false, isset( $pagename_parts[0] ) ? $pagename_parts[0] : false )
```



[Hooks](Hooks)
