## Auto-generated Example

```php
add_filter(
   'friends_author_post_type',
    function(
        $get,
        $this
    ) {
        // Your code here.
        return $get;
    },
    10,
    2
);
```

## Parameters

- `$get`
- `$this`

## Files

- [includes/class-user.php:525](https://github.com/akirk/friends/blob/main/includes/class-user.php#L525)
```php
apply_filters( 'friends_author_post_type', $query->get( 'post_type' ), $this )
```



[← All Hooks](Hooks)
