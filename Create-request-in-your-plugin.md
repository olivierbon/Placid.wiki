You can utilise Placid in your own plugins pretty quickly, you will get the response back from the API which you can then do whatever you wish with it.

So to create a simple request simply do the following:

```php
$config = array(
	'url' => 'http://api.myapi.com'
	'query' => array(
		'limit' => 2
	)
);

$response = craft()->placid_requests->request(null, $config);
```