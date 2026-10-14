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

- [integrations/class-enable-mastodon-apps.php:227](https://github.com/akirk/friends/blob/main/integrations/class-enable-mastodon-apps.php#L227)
```php
apply_filters( 'mastodon_api_status', null, $post->ID, array() )
```

- [includes/class-messages.php:723](https://github.com/akirk/friends/blob/main/includes/class-messages.php#L723)
```php
apply_filters( 'mastodon_api_status', null, $last_status->ID )
```

- [includes/class-messages.php:857](https://github.com/akirk/friends/blob/main/includes/class-messages.php#L857)
```php
apply_filters( 'mastodon_api_status', null, $post_id )
```



[← All Hooks](Hooks)
