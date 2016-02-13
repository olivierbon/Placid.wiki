Once you have set up your request in the admin area you'll be able to display the response in your templates using the variables below.  

`craft.placid.request(requestHandle)`
This is the main placid variable, use this to get the data from the request 

```twig
{% set timeline = craft.placid.request('twitterFeed', options) %}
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