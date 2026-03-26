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

- [includes/class-messages.php:622](https://github.com/akirk/friends/blob/main/includes/class-messages.php#L622)
```php
apply_filters( 'mastodon_api_account', null, $message->post_author )
```

- [feed-parsers/class-feed-parser-activitypub.php:327](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L327)
```php
apply_filters( 'mastodon_api_account', null, $friend_user->ID, null, $post_id )
```

- [feed-parsers/class-feed-parser-activitypub.php:356](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L356)
```php
apply_filters( 'mastodon_api_account', null, $attributed_to_url )
```

- [feed-parsers/class-feed-parser-activitypub.php:763](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L763)
```php
apply_filters( 'mastodon_api_account', null, $user_feed->get_friend_user()->ID )
```



[← All Hooks](Hooks)
