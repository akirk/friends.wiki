## Auto-generated Example

```php
add_filter(
   'friends_news_entries',
    function( array $string_list ) {
        // Your code here.
        return $string_list;
    }
);
```

## Parameters

- *`array`* `$string_list`

## Files

- [includes/class-admin.php:613](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L613)
```php
apply_filters(
			'friends_news_entries',
			array(
				array(
					'version'           => '4.0',
					'title'             => __( '4.0: A Major Update', 'friends' ),
					'template'          => 'admin/welcome-4-0',
					'migration_version' => '4.0.0',
				),
				array(
					'version'  => '3.3',
					'title'    => __( '3.3: Styling Overhaul', 'friends' ),
					'template' => 'admin/news-3-3',
				),
				array(
					'version'  => '3.0',
					'title'    =>
// ...
```



[← All Hooks](Hooks)
