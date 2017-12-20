Add this to your code after you have attempted to send something to see the errors
```php
// Your Instance should be already running and
//  the following goes after the requests were made.
print_r($pushthis->errors);
```