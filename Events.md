## onBeforeRequest

Your own plugin can use Placid to handle requests before they are initiated. You have a few things available to you when using this event:

- `$event->makeRequest` - whether to actually make the call (default is true)
- `$event->bypassCache` - Whether to bypass the cache and make a call (regardless of other settings, default is false)
- `$event->params['request']` - This is a Guzzle Request object see Guzzle docs for more info

```php
craft()->on('placid_requests.onBeforeRequest', function(PlacidBeforeRequestEvent $event) {
	$requestObject = $event->params['request'];
	$event->bypassCache = true
	$event->makeRequest = false;
});
```

## onAfterRequest

You can use your own plugin to be notified when a request has been successful and there is a response. This could be helpful if you want to save a request as entries in your plugin, or something.

```php
craft()->on('placid_requests.onAfterRequest', function(PlacidAfterRequestEvent $event) {
	$responseObject = $event->params['response'];
});
```