## Auto-generated Example

```php
add_action(
   '_get_template_part_*',
    function(
        $slug = null,
        $name = null,
        $args = null
    ) {
        // Your code here.
    }
);
```

## Parameters

- `$slug`
- `$name`
- `$args`

## Files

- [includes/class-gamajo-template-loader-1-4-0.php:93](https://github.com/akirk/friends/blob/main/includes/class-gamajo-template-loader-1-4-0.php#L93)
```php
do_action( $this->filter_prefix . '_get_template_part_' . $slug, $slug, $name, $args )
```



[← All Hooks](Hooks)
