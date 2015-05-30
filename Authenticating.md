In order to query API's that require authentication, such as twitter, you will need to install the OAuth plugin by Dukt

Not having this installed will not cause Placid to not work, it just means you will only be able to GET requests from open API's, like dribbble.

### Access tokens

Placid now supports access tokens that get added to requests, even if you are using custom parameters in your templates.

**All tokens are hashed in the database and only admins will be able to see the token in the admin area**

#### Creating a token

To create an access token, simply click 'Add access token', fill out the two fields on the edit screen and save.

Once you have done this you will be able to select the token when you edit a request. This token will then be attached every time that request is called.

**All access tokens now get sent through the request headers, this is better for security**, so if you have chosen an access token when creating a request, you **do not** need to manually add it in the headers table.