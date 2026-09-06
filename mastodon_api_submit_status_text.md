## Auto-generated Example

```php
add_filter(
   'mastodon_api_submit_status_text',
    function(
        $status_text,
        $in_reply_to_id,
        $visibility
    ) {
        // Your code here.
        return $status_text;
    },
    10,
    3
);
```

## Parameters

- `$status_text`
- `$in_reply_to_id`
- `$visibility`

## Files

- [includes/class-messages.php:784](https://github.com/akirk/friends/blob/main/includes/class-messages.php#L784)
```php
apply_filters( 'mastodon_api_submit_status_text', $status_text, $in_reply_to_id, $visibility )
```



[← All Hooks](Hooks)
