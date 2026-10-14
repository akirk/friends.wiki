## Auto-generated Example

```php
add_filter(
   'mastodon_api_account',
    function(
        $ret,
        $user_id,
        $request = null,
        $ret = null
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
- `$user_id` Other variable names: `$account_id`, `$ID`, `$attributed_to_url`, `$get_friend_user_->id`
- `$request` Other variable names: `$ret`
- `$ret` Other variable names: `$post_id`

## Files

- [integrations/class-enable-mastodon-apps.php:221](https://github.com/akirk/friends/blob/main/integrations/class-enable-mastodon-apps.php#L221)
```php
apply_filters( 'mastodon_api_account', null, $user_id, $request, null )
```

- [includes/class-messages.php:729](https://github.com/akirk/friends/blob/main/includes/class-messages.php#L729)
```php
apply_filters( 'mastodon_api_account', null, $account_id )
```

- [feed-parsers/class-feed-parser-activitypub.php:340](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L340)
```php
apply_filters( 'mastodon_api_account', null, $friend_user->ID, null, $post_id )
```

- [feed-parsers/class-feed-parser-activitypub.php:373](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L373)
```php
apply_filters( 'mastodon_api_account', null, $attributed_to_url )
```

- [feed-parsers/class-feed-parser-activitypub.php:788](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L788)
```php
apply_filters( 'mastodon_api_account', null, $user_feed->get_friend_user()->ID )
```



[← All Hooks](Hooks)
