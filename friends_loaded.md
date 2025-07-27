
Friends has loaded.


You can now assume that all the Friends hooks and objects are available.

## Example

```php
add_action( 'friends_loaded', function( Friends $friends ) {
     add_action( 'init', 'initialize_my_plugin' );
} );
```

## Parameters

- *`Friends\Friends`* `$friends` The friends object.

## Files

- [includes/class-friends.php:150](https://github.com/akirk/friends/blob/main/includes/class-friends.php#L150)
```php
do_action( 'friends_loaded', $this )
```



[← All Hooks](Hooks)
