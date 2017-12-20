Authorizing Payload Request
```php
// Create Instance
$pushthis = new Pushthis('key', 'secret', 'Access Point');

// Provide the Channel and SocketId
//  If you give true for the boolean they are allowed in.
$pushthis->authorize(boolean, "channel", "socketId"); //
```