## Auto-generated Example

```php
add_filter(
   'friends_friend_posts_query_viewable',
    function(
        bool $false,
        $pagename_parts
    ) {
        // Your code here.
        return $false;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$false`
- `$pagename_parts`

## Files

- [includes/class-frontend.php:2186](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L2186)
```php
apply_filters( 'friends_friend_posts_query_viewable', false, isset( $pagename_parts[0] ) ? $pagename_parts[0] : false )
```



[← All Hooks](Hooks)
