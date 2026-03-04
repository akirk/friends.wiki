## Auto-generated Example

```php
add_filter(
   'mastodon_api_account',
    function(
        $ret,
        $post_author,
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
- `$post_author` Other variable names: `$ID`, `$attributed_to_url`, `$get_friend_user_->id`
- `$ret`
- `$post_id`

## Files

- [includes/class-messages.php:766](https://github.com/akirk/friends/blob/main/includes/class-messages.php#L766)
```php
apply_filters( 'mastodon_api_account', null, $message->post_author )
```

- [feed-parsers/class-feed-parser-activitypub.php:281](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L281)
```php
apply_filters( 'mastodon_api_account', null, $friend_user->ID, null, $post_id )
```

- [feed-parsers/class-feed-parser-activitypub.php:310](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L310)
```php
apply_filters( 'mastodon_api_account', null, $attributed_to_url )
```

- [feed-parsers/class-feed-parser-activitypub.php:555](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L555)
```php
apply_filters( 'mastodon_api_account', null, $user_feed->get_friend_user()->ID )
```



[← All Hooks](Hooks)
