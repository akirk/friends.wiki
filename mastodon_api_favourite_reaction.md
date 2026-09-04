## Auto-generated Example

```php
add_filter(
   'mastodon_api_favourite_reaction',
    function(
        $apply_filters,
        $ret
    ) {
        // Your code here.
        return $apply_filters;
    },
    10,
    2
);
```

## Parameters

- `$apply_filters`
- `$ret`

## Files

- [integrations/class-enable-mastodon-apps.php:117](https://github.com/akirk/friends/blob/main/integrations/class-enable-mastodon-apps.php#L117)
```php
apply_filters( 'mastodon_api_favourite_reaction', apply_filters( 'friends_favourites_emoji', '2764' ), null )
```



[← All Hooks](Hooks)
