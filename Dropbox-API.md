#Dropbox API

##Dropbox Authorization

Dropbox authorization uses the [Dropbox Core API](https://www.dropbox.com/developers/core/docs#oa2-authorize) to retrieve access tokens. There are two ways of retrieving access tokens with the OAuth2 protocol. One method is optimized for client-side authorization, the other is optimized for server-side authorization. We have chosen to use the server-side authorization flow.

The authorization flow looks the following:
 1. upon a request for __*'/auth/dropbox'*__, redirect to __*'https://www.dropbox.com/1/oauth2/authorize'*__
 2. After the user authorizes our application there, their server will redirect the user back to our server, along with the authorization code. The url we are redirected back to is __*'/auth/dropbox/callback'*__. The request handler for this url has access to the authorization code. Currently, it immediately requests an access token using the `getToken` function. 'getToken' returns a promise for the token.

##Dropbox API

