## Auto-generated Example

```php
add_filter(
   'mastodon_api_account',
    function(
        $ret,
        $account_id,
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
- `$account_id` Other variable names: `$ID`, `$attributed_to_url`, `$get_friend_user_->id`
- `$ret`
- `$post_id`

## Files

- [includes/class-messages.php:651](https://github.com/akirk/friends/blob/main/includes/class-messages.php#L651)
```php
apply_filters( 'mastodon_api_account', null, $account_id )
```

- [feed-parsers/class-feed-parser-activitypub.php:329](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L329)
```php
apply_filters( 'mastodon_api_account', null, $friend_user->ID, null, $post_id )
```

- [feed-parsers/class-feed-parser-activitypub.php:362](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L362)
```php
apply_filters( 'mastodon_api_account', null, $attributed_to_url )
```

- [feed-parsers/class-feed-parser-activitypub.php:769](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L769)
```php
apply_filters( 'mastodon_api_account', null, $user_feed->get_friend_user()->ID )
```



[← All Hooks](Hooks)
