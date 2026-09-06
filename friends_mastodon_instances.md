## Auto-generated Example

```php
add_filter(
   'friends_mastodon_instances',
    function( array $string_list ) {
        // Your code here.
        return $string_list;
    }
);
```

## Parameters

- *`array`* `$string_list`

## Files

- [templates/frontend/add-friend-form.php:39](https://github.com/akirk/friends/blob/main/templates/frontend/add-friend-form.php#L39)
```php
apply_filters(
					'friends_mastodon_instances',
					array(
						'mastodon.social',
						'mastodon.online',
						'fosstodon.org',
						'hachyderm.io',
						'infosec.exchange',
						'indieweb.social',
					)
				)
```



[← All Hooks](Hooks)
