## Auto-generated Example

```php
add_filter(
   'mastodon_api_bookmark_reaction',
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

- [integrations/class-enable-mastodon-apps.php:113](https://github.com/akirk/friends/blob/main/integrations/class-enable-mastodon-apps.php#L113)
```php
apply_filters( 'mastodon_api_bookmark_reaction', apply_filters( 'friends_bookmarks_emoji', '2b50' ), null )
```



[← All Hooks](Hooks)
