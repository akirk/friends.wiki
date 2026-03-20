## Auto-generated Example

```php
add_filter(
   'friends_keyword_search_fields',
    function( array $string_list ) {
        // Your code here.
        return $string_list;
    }
);
```

## Parameters

- *`array`* `$string_list`

## Files

- [includes/class-feed.php:255](https://github.com/akirk/friends/blob/main/includes/class-feed.php#L255)
```php
apply_filters( 'friends_keyword_search_fields', array( 'post_title', 'post_content' ) )
```



[← All Hooks](Hooks)
