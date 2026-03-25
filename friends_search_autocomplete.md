
$result = '<a href="' . esc_url( add_query_arg( 'name', $q, admin_url( 'admin.php?page=add-friend' ) ) ) . '" class="has-icon-left">';
			$result .= '<span class="ab-icon dashicons dashicons-businessperson"><span class="ab-icon dashicons dashicons-plus"></span></span>';
			$result .= 'Add friend';
			$result .= ' <small>';
			$result .= esc_html( $q );
			$result .= '</small></a>';
			$results[] = $result;

## Auto-generated Example

```php
add_filter(
   'friends_search_autocomplete',
    function(
        $results,
        $q
    ) {
        // Your code here.
        return $results;
    },
    10,
    2
);
```

## Parameters

- `$results`
- `$q`

## Files

- [includes/class-frontend.php:1161](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L1161)
```php
apply_filters( 'friends_search_autocomplete', $results, $q )
```



[← All Hooks](Hooks)
