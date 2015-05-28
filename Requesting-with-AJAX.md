As of version `1.2.5` you can use AJAX to get requests, you should consider this in Beta at the moment, but I will be working on improving and adding functionality in time.

```
$.get('{{ actionUrl('placid/requests/request', { handle : 'REQUEST_HANDLE'}) }}', function(response){
		//.. do some jquery stuff with response
});
```