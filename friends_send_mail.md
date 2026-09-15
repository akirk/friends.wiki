## Auto-generated Example

```php
add_filter(
   'friends_send_mail',
    function(
        bool $true,
        $to,
        $subject,
        $message,
        $headers,
        $attachments
    ) {
        // Your code here.
        return $true;
    },
    10,
    6
);
```

## Parameters

- *`bool`* `$true`
- `$to`
- `$subject`
- `$message`
- `$headers`
- `$attachments`

## Files

- [includes/class-notifications.php:652](https://github.com/akirk/friends/blob/main/includes/class-notifications.php#L652)
```php
apply_filters( 'friends_send_mail', true, $to, $subject, $message, $headers, $attachments )
```



[← All Hooks](Hooks)
