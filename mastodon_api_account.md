## Auto-generated Example

```php
add_filter(
   'mastodon_api_account',
    function(
        $ret,
        $ID,
        $ret = null,
        $post_id = null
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
- `$ID` Other variable names: `$attributed_to_url`, `$get_friend_user_->id`, `$account_id`, `$user_id`
- `$ret` Other variable names: `$request`
- `$post_id` Other variable names: `$ret`

## Files

- [feed-parsers/class-feed-parser-activitypub.php:336](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L336)
```php
apply_filters( 'mastodon_api_account', null, $friend_user->ID, null, $post_id )
```

- [feed-parsers/class-feed-parser-activitypub.php:369](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L369)
```php
apply_filters( 'mastodon_api_account', null, $attributed_to_url )
```

- [feed-parsers/class-feed-parser-activitypub.php:783](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L783)
```php
apply_filters( 'mastodon_api_account', null, $user_feed->get_friend_user()->ID )
```

- [includes/class-messages.php:708](https://github.com/akirk/friends/blob/main/includes/class-messages.php#L708)
```php
apply_filters( 'mastodon_api_account', null, $account_id )
```

- [integrations/class-enable-mastodon-apps.php:221](https://github.com/akirk/friends/blob/main/integrations/class-enable-mastodon-apps.php#L221)
```php
apply_filters( 'mastodon_api_account', null, $user_id, $request, null )
```



[← All Hooks](Hooks)
