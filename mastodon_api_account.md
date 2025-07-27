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
- `$post_author` Other variable names: `$ID`, `$attributedTo`, `$get_friend_user_->id`
- `$ret`
- `$post_id`

## Files

- [includes/class-messages.php:767](https://github.com/akirk/friends/blob/main/includes/class-messages.php#L767)
```php
apply_filters( 'mastodon_api_account', null, $message->post_author )
```

- [feed-parsers/class-feed-parser-activitypub.php:258](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L258)
```php
apply_filters( 'mastodon_api_account', null, $friend_user->ID, null, $post_id )
```

- [feed-parsers/class-feed-parser-activitypub.php:264](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L264)
```php
apply_filters( 'mastodon_api_account', null, $meta['attributedTo']['id'] )
```

- [feed-parsers/class-feed-parser-activitypub.php:372](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser-activitypub.php#L372)
```php
apply_filters( 'mastodon_api_account', null, $user_feed->get_friend_user()->ID )
```



[← All Hooks](Hooks)
