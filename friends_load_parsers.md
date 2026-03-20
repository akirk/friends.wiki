
Time to register your parser.


You'll receive the feed object on which you need to call `register_parser()`.

## Example

```php
add_action( 'friends_load_parsers', function( Friends\Feed $friends_feed ) {
    $friends_feed->register_parser( 'simplepie', new Feed_Parser_SimplePie( $friends_feed ) );
} );
```

## Parameters

- *`Friends\Feed`* `$feed` The feed object.

## Files

- [includes/class-friends.php:160](https://github.com/akirk/friends/blob/main/includes/class-friends.php#L160)
```php
do_action( 'friends_load_parsers', $this->feed )
```



[← All Hooks](Hooks)
