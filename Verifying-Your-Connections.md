In the Pushthis.io class you can add the CACert file for CURL and verify the connection with just *one* file!

Once you have the file you can use the following code function to add the file to the class for CURL to use.

```php
$pushthis = new Pushthis('key', 'secret', 'Access Point');
$pusthis->setPem("cacert.pem");
```

##### If you dont have the pem File you can find it in the [Example folder](https://github.com/pushthis/pushthis-php-http/tree/master/examples) of the repository or [online](https://curl.haxx.se/ca/) for the up-to-date file.

---

### What is the Point of doing this?
When you connect to Pushthis.io and you are not sure if the connection is private and you are sure that you are using HTTPS you can add the pem file to verify the SSL Cert for the Connection given from the server you connect to.