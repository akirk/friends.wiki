
Hook to output debug content for a specific migration via AJAX.

## Auto-generated Example

```php
add_action(
   'friends_migration_debug_*',
    function( array $status = null ) {
        // Your code here.
    }
);
```

## Parameters

- *`array`* `$status` The migration status.

## Files

- [includes/class-migration.php:876](https://github.com/akirk/friends/blob/main/includes/class-migration.php#L876)
```php
do_action( 'friends_migration_debug_' . $migration_id, $status )
```



[← All Hooks](Hooks)
