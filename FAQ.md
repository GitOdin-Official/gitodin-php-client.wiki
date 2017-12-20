### Do I have to use `$pushthis->setChannel("blah");` every time.
No, You are able to use the Send Function directly without having to set the channel and event.

But if you do not use `setChannel` and `setEvent` you will have to manually define it every time!
```php
$pushthis = new Pushthis('key', 'secret', 'Access Point');
$pushthis->send(array(
	'channel' => 'the_chat',
	'event' => 'new_message',
	'data' => array(
		'username' => 'john_doe',
		'file_name'  => 'Hello Everyone!'
	)
));
```

---

### If I use `setChannel("blah");` and `setEvent("other");` can I change it after?
Yes, you can either run the function again, redefining it or you can specify the channel or even in the request directly.

The functions `setChannel` and `setEvent` set defaults for when you *don't* specify it in the request directly.
```php
$pushthis = new Pushthis('key', 'secret', 'Access Point');
$pushthis->setChannel("hub"); // Setting the default channel to hub.
$pushthis->send(array(
	'channel' => 'the_chat', /* Going to the_chat */
	'event' => 'new_message',
	'data' => array(
		'username' => 'john_doe',
		'file_name'  => 'Hello Everyone!'
	)
));

$pushthis->send(array(
	/* Going to hub */
	'event' => 'new_message',
	'data' => array(
		'username' => 'john_doe',
		'file_name'  => 'Hello Everyone!'
	)
));
```