
Hook to add debug information to the migrations page.
Used by friends-debugger to show detailed migration diagnostics.

## Auto-generated Example

```php
add_action(
   'friends_migrations_debug',
    function( array $statuses ) {
        // Your code here.
    }
);
```

## Parameters

- *`array`* `$statuses` All migration statuses.

## Files

- [templates/admin/migrations.php:104](https://github.com/akirk/friends/blob/main/templates/admin/migrations.php#L104)
```php
do_action( 'friends_migrations_debug', $args['statuses'] )
```



[← All Hooks](Hooks)
