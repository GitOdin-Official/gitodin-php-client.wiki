Below you can send multiple payloads at once using the Queue
```php
// Create new Instance
$pushthis = new Pushthis('key', 'secret', 'Access Point');

// Payload 1
$pushthis->add(array(
	'channel' => 'the_chat',
	'event' => 'new_message',
	'data' => array(
		'username' => 'john_doe',
		'file_name'  => 'Hello Everyone!'
	)
));

// Payload Number 2
$pushthis->add(array(
	'channel' => 'system',
	'event' => 'alert',
	'data' => array(
		'username' => 'john_doe',
		'message'  => 'THE INTERNET IS OFFLINE!'
	)
));

// Sending the Stored Payloads
$pushthis->send();
```