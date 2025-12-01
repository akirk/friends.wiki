
Time to register your theme.


You'll receive the frontend object on which you need to call `register_theme()`.

## Example

```php
add_action( 'friends_load_themes', function( Friends\Frontend $friends_frontend ) {
    $friends_frontend->register_theme( 'Mastodon', 'mastodon' );
} );
```

## Parameters

- *`Friends\Frontend`* `$frontend` The frontend object.

## Files

- [includes/class-friends.php:185](https://github.com/akirk/friends/blob/main/includes/class-friends.php#L185)
```php
do_action( 'friends_load_themes', $this->frontend )
```



[← All Hooks](Hooks)
