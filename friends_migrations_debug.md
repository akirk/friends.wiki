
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

- [includes/class-admin.php:3828](https://github.com/akirk/friends/blob/main/includes/class-admin.php#L3828)
```php
do_action( 'friends_migrations_debug', $statuses )
```



[← All Hooks](Hooks)
