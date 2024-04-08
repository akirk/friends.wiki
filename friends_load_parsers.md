### Generic Example

```php
add_action(
    'friends_load_parsers',
    function ( $this->feed ) {
        // Your code here
    }
);
```

## Parameters

- `$this->feed`

## Files

- [includes/class-friends.php:138](https://github.com/akirk/friends/blob/main/includes/class-friends.php#L138)
```php
do_action( 'friends_load_parsers', $this->feed )
```



[Hooks](Hooks)
