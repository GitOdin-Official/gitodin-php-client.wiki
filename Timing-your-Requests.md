In PHP you can time how long it takes to process your Script.

If you'd like to do that as well you can add the following to the beginning of your script:

```php
define("START_TIME", microtime(true));
register_shutdown_function(function(){
	echo '<div style="position: fixed;bottom: 0px;font-size: 12px;color: rgb(51, 51, 51);font-family: Arial, Helvetica, sans-serif;cursor: default;z-index: 9999;line-height: 1;vertical-align: baseline;user-select: none;background: rgb(241, 237, 237);padding: 5px;border-width: 1px 1px 0px;border-style: solid solid solid;border-color: rgb(145, 145, 145) rgb(145, 145, 145) rgb(145, 145, 145);border-image: initial;border-bottom: 0px;outline: 0px;margin: 0px;">'. (microtime(true) - START_TIME) .'</div>';
});
```

This will add the Total time it took to process the Request in the Bottom Left Side of your screen.

> ![Total Time - Preview](https://i.imgur.com/prxakdM.png)