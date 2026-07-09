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
- `$ID` Other variable names: `$attributed_to_url`, `$get_friend_user_->id`, `$account_id`
- `$ret`
- `$post_id`

## Files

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

- [includes/class-messages.php:656](https://github.com/akirk/friends/blob/main/includes/class-messages.php#L656)
```php
apply_filters( 'mastodon_api_account', null, $account_id )
```



[← All Hooks](Hooks)
