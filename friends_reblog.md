
Reblogs a post

### Generic Example

```php
add_filter(
    'friends_reblog',
    function (
        Friends\null $null,
        $post
    ) {
        // Your code here
        return $null;
    },
    10,
    2
);
```

## Parameters

- *`Friends\null`* `$null`
- `$post` Other examples: `$post_id`

## Files

- [includes/class-frontend.php:326](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L326)
```php
apply_filters( 'friends_reblog', null, $post )
```

- [feed-parsers/class-feed-parser-activitypub.php:1801](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L1801)
```php
apply_filters( 'friends_reblog', null, $post_id )
```



[Hooks](Hooks)
