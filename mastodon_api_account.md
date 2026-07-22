## Auto-generated Example

```php
add_filter(
   'mastodon_api_account',
    function(
        $ret,
        $account_id,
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
- `$account_id` Other variable names: `$user_id`, `$ID`, `$attributed_to_url`, `$get_friend_user_->id`
- `$request` Other variable names: `$ret`
- `$ret` Other variable names: `$post_id`

## Files

- [includes/class-messages.php:656](https://github.com/akirk/friends/blob/main/includes/class-messages.php#L656)
```php
apply_filters( 'mastodon_api_account', null, $account_id )
```

- [integrations/class-enable-mastodon-apps.php:188](https://github.com/akirk/friends/blob/main/integrations/class-enable-mastodon-apps.php#L188)
```php
apply_filters( 'mastodon_api_account', null, $user_id, $request, null )
```

- [feed-parsers/class-feed-parser-activitypub.php:334](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L334)
```php
apply_filters( 'mastodon_api_account', null, $friend_user->ID, null, $post_id )
```

- [feed-parsers/class-feed-parser-activitypub.php:367](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L367)
```php
apply_filters( 'mastodon_api_account', null, $attributed_to_url )
```

- [feed-parsers/class-feed-parser-activitypub.php:781](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L781)
```php
apply_filters( 'mastodon_api_account', null, $user_feed->get_friend_user()->ID )
```



[← All Hooks](Hooks)
