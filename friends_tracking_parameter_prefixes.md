
Filter the list of tracking parameter prefixes to strip from URLs.

## Auto-generated Example

```php
add_filter(
   'friends_tracking_parameter_prefixes',
    function( array $prefixes_list_of_parameter_prefixes_to_strip ) {
        // Your code here.
        return $prefixes_list_of_parameter_prefixes_to_strip;
    }
);
```

## Parameters

- *`array`* `$prefixes_list_of_parameter_prefixes_to_strip` Other variable names: `$string_list`

## Files

- [feed-parsers/class-feed-parser.php:113](https://github.com/akirk/friends/blob/main/feed-parsers/class-feed-parser.php#L113)
```php
apply_filters(
			'friends_tracking_parameter_prefixes',
			array(
				'utm_',      // Google Analytics.
				'mtm_',      // Matomo.
				'pk_',       // Piwik/Matomo.
			)
		)
```



[← All Hooks](Hooks)
