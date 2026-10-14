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
					'version'  => '4.4',
					'title'    => __( '4.4: Content Warnings', 'friends' ),
					'template' => 'admin/news-4-4',
				),
				array(
					'version'  => '4.3',
					'title'    => __( '4.3: Link Previews', 'friends' ),
					'template' => 'admin/news-4-3',
				),
				array(
					'version'  => '4.2',
					'title'    => __( '4.2: Direct Messages', 'friends'
// ...
```



[← All Hooks](Hooks)
