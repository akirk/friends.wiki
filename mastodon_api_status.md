## Auto-generated Example

```php
add_filter(
   'mastodon_api_status',
    function(
        $ret,
        $ID,
        array $array = null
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
- *`array`* `$array`

## Files

- [includes/class-messages.php:702](https://github.com/akirk/friends/blob/main/includes/class-messages.php#L702)
```php
apply_filters( 'mastodon_api_status', null, $last_status->ID )
```

- [includes/class-messages.php:836](https://github.com/akirk/friends/blob/main/includes/class-messages.php#L836)
```php
apply_filters( 'mastodon_api_status', null, $post_id )
```

- [integrations/class-enable-mastodon-apps.php:223](https://github.com/akirk/friends/blob/main/integrations/class-enable-mastodon-apps.php#L223)
```php
apply_filters( 'mastodon_api_status', null, $post->ID, array() )
```



[← All Hooks](Hooks)
