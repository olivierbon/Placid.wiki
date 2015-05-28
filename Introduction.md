Placid is a Craft plugin which makes it easy to use REST services in your twig templates, whether thats getting a twitter feed, showing off dribbble shots or getting the weather, Placid has got you covered.

### Requirements

- Craft 2 and above

**Optional plugins**

- [OAuth 0.9.60](https://github.com/dukt/craft-oauth/releases/tag/0.9.60) plugin (for twitter authentication)

### Installing

- Download and unzip placid 
- Upload the entire placid directory to craft/plugins
- Install placid in the admin area

### Updating

Same as above then just refresh the admin area

# Authenticating requests

In order to query API's that require authentication, such as twitter, you will need to install the OAuth plugin by Dukt

Not having this installed will not cause Placid to not work, it just means you will only be able to GET requests from open API's, like dribbble.

# Create your first request

Once you have installed Placid you will be able to access it's area via the navigation at the top of the admin area.  

![Create request](http://alecritson.co.uk/images/content/projects/placid-requests-1.jpg)  

Placid comes preloaded with a dribbble shots api request which you can use straight away. For more info on using Placid in your templates, refer to Getting requests.

Click Add request to add a new request.

![Create request](http://alecritson.co.uk/images/content/projects/placid-new-request.jpg)  

If you are using the OAuth plugin and you have set up your providers, you will see an Authentication drop down, where you will be able to select how you wish to authenticate the request.

- Name - The name of your request
- Handle - The handle used in templates (self generating)
- Url - This is the full url of the API you are targeting, including any file extentions i.e. .com/1.1/statuses/mentions_timeline.json
- Params - List params, each row is a new key and value which gets attached to each request 

Once you have filled out the required fields, click save and it will appear in the listing