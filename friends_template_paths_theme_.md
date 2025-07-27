## Auto-generated Example

```php
add_filter(
   'friends_template_paths_theme_',
    function( $file_paths ) {
        // Your code here.
        return $file_paths;
    }
);
```

## Parameters

- `$file_paths`

## Files

- [includes/class-frontend.php:277](https://github.com/akirk/friends/blob/main/includes/class-frontend.php#L277)
```php
apply_filters( 'friends_template_paths_theme_' . $this->theme, $file_paths )
```



[← All Hooks](Hooks)
