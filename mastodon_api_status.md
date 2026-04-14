## Auto-generated Example

```php
add_filter(
   'mastodon_api_status',
    function(
        $ret,
        $ID
    ) {
        // Your code here.
        return $ret;
    },
    10,
    2
);
```

## Parameters

- `$ret`
- `$ID` Other variable names: `$post_id`

## Files

- [includes/class-messages.php:619](https://github.com/akirk/friends/blob/main/includes/class-messages.php#L619)
```php
apply_filters( 'mastodon_api_status', null, $last_status->ID )
```

- [includes/class-messages.php:753](https://github.com/akirk/friends/blob/main/includes/class-messages.php#L753)
```php
apply_filters( 'mastodon_api_status', null, $post_id )
```



[← All Hooks](Hooks)
