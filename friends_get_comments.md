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
- `$post_id`

## Files

- [includes/class-frontend.php:663](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L663)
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



[Hooks](Hooks)
