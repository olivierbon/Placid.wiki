Once you have set up your request in the admin area you'll be able to display the response in your templates using the variables below.  

`craft.placid.request(requestHandle)`
This is the main placid variable, use this to get the data from the request 

```twig
{% set timeline = craft.placid.request('twitterFeed', options) %}

{# Get the http status code that was sent from Twitter #}
{{ timeline.status }}

{% for tweet in timeline.data %}
  {{ tweet.text }}
{% endfor %}
```

#### Available config

```twig
{% set options = {
  path : 'some/path',
  method : 'GET',
  cache : true,
  duration : 50000,
  query : {
    limit : 5,
    category : 'web-design'
  },
  headers : {
  	Authorization : 'Bearer some-token-goes-here'
  }
} %}
```

**New in 1.8.121**

You can now set dynamic segments within your requests, for example. If the url for your request looks like this:

```
http://someapi.com/posts/{foo}/tagged/{bar}
```

You can do this in your template:

```twig
{% set request = craft.placid.request('recipes', {
   segments: {
    foo: 'hello',
    bar: 'cello'
   }
}) %}
```

Your url now looks like this:

```
http://someapi.com/posts/hello/tagged/cello
```

>Neat!