
This template contains the comments content in the footer for an article on /friends/.

## Auto-generated Example

```php
add_filter(
   'friends_get_comments',
    function(
        $comments,
        $_post_id
    ) {
        // Your code here.
        return $comments;
    },
    10,
    2
);
```

## Parameters

- `$comments`
- `$_post_id` Other variable names: `$post_id`

## Files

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

- [includes/class-frontend.php:1467](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L1467)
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



[← All Hooks](Hooks)
