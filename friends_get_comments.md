## Auto-generated Example

```php
add_filter(
    'friends_get_comments',
    function (
        array $array,
        $post_id
    ) {
        // Your code here
        return $array;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$array`
- `$post_id` Other variable names: `$_post_id`

## Files

- [includes/class-frontend.php:705](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L705)
```php
apply_filters(
			'friends_get_comments',
			get_comments(
				array(
					'post_id' => $post_id,
					'status'  => 'approve',
					'order'   => 'ASC',
				)
			),
			$post_id
		)
```

- [templates/frontend/parts/comments-content.php:13](https://github.com/akirk/friends/blob/main/templates/frontend/parts/comments-content.php#L13)
```php
apply_filters(
		'friends_get_comments',
		get_comments(
			array(
				'post_id' => $_post_id,
				'status'  => 'approve',
				'order'   => 'ASC',
				'orderby' => 'comment_date_gmt',
			)
		),
		$_post_id
	)
```



[Hooks](Hooks)
