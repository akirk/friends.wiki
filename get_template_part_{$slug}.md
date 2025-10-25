## Auto-generated Example

```php
add_action(
   'get_template_part_*',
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

- [includes/class-gamajo-template-loader-1-4-0.php:92](https://github.com/akirk/friends/blob/main/includes/class-gamajo-template-loader-1-4-0.php#L92)
```php
do_action( 'get_template_part_' . $slug, $slug, $name, $args )
```



[← All Hooks](Hooks)
