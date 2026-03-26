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
- `$ID` Other variable names: `$attributed_to_url`, `$get_friend_user_->id`, `$post_author`
- `$ret`
- `$post_id`

## Files

- [feed-parsers/class-feed-parser-activitypub.php:292](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L292)
```php
apply_filters( 'mastodon_api_account', null, $friend_user->ID, null, $post_id )
```

- [feed-parsers/class-feed-parser-activitypub.php:321](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L321)
```php
apply_filters( 'mastodon_api_account', null, $attributed_to_url )
```

- [feed-parsers/class-feed-parser-activitypub.php:728](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L728)
```php
apply_filters( 'mastodon_api_account', null, $user_feed->get_friend_user()->ID )
```

- [includes/class-messages.php:622](https://github.com/akirk/friends/blob/main/includes/class-messages.php#L622)
```php
apply_filters( 'mastodon_api_account', null, $message->post_author )
```



[← All Hooks](Hooks)
