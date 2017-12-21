## I get nothing back from the Send Function.

The only reason you don't get something back from the send function is when CURL has an Error. Try checking the error list for the errors.
```php
print_r($pushthis->errors);
```

---

## I keep getting this error `URL is not the Auth Access Point. Please Refer to the Pushthis.io Documentation for more information.`

This is because you are trying to Auth a socket connection on the Payload API.

> When you create the Class you provide your `$key, $secret, $region_server_name`, If you give a API URL and you try to do authorization on it to allow or deny connections, it will fail since it is not the same Access Point. To do so please read the documentation found on the [Pushthis.io Website](https://pushthis.io/documentation) to find the correct URL for your region.

---

## I keep getting this error `URL is not the API Access Point. Please Refer to the Pushthis.io Documentation for more information.`

This is because you are trying to Send a payload to the Auth API.

> When you create the Class you provide your `$key, $secret, $region_server_name`, If you give the Auth URL and you try to send a payload on it to send messages, it will fail since it is not the same Access Point. To do so please read the documentation found on the [Pushthis.io Website](https://pushthis.io/documentation) to find the correct URL for your region.

---

## I get `Couldn't resolve host. The given remote host was not resolved.` from the Error Array

This is a CURL Error. Make sure that you have the correct Access Point URL and your Firewall is not blocking it.

---

## `The URL was not properly formatted.`

You have entered a URL that CURL can not process, Check the [Pushthis.io Website](https://pushthis.io/documentation) for the Access URLs.

---

###### Check [here](https://curl.haxx.se/libcurl/c/libcurl-errors.html) for other CURL specific error not shown here.