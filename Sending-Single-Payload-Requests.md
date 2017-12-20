Below is the Code that will allow you send a Single Payload to [Pushthis.io](https://pushthis.io/)
```php
$pushthis = new Pushthis('key', 'secret', 'Access Point');
$pushthis->setChannel('channel');
$pushthis->setEvent('event');
$pushthis->send(array(
    'username' => 'john_doe',
    'message'  => 'Hello Everyone!'
));
```