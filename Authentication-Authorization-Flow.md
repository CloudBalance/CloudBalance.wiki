#Authentication and Authorization

Currently, the server operates without a database. Each time a user uses the web app, they go through the same authentication process. Currently, the result of the authentication process are a JWT encoded dropbox OAuth access token and a JWT encoded drive OAuth access token that are stored on the browser in the domain's [sessionStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window.sessionStorage).

Currently, a user *must* have both a Dropbox account and a Drive account for the app to work, since there is no flow to skip authorization of either cloud storage service.

An overview of the current flow is:
 1. User visits the homepage (and is not logged in)
 2. User is redirected to '*/login*'
 3. '*/login*' redirects to '*/account/login*'
 4. '*/account/login*' redirects to '*/auth/drive*'
 5. '*/auth/drive*' is the entry point to the [Google Drive OAuth](#googledrive) process
 6. After the Drive Oauth flow completes, the user is taken to the next OAuth process, currently the [Dropbox OAuth](#dropbox) process
 7. After the Dropbox OAuth flow completes, the user is redirected back to the homepage

This process is divided clearly into two parts. 

The first part, steps 1 to 3, can be considered local authorization flow. In this part, the user needs to authenticate themselves to our server. The reason why we can "skip" (by skip, we mean chain a lot of redirects) this part entirely is because the access tokens returned by each 3rd party is enough. 

The second part of the process is requesting access tokens from the 3rd party resource holders using the OAuth protocol. For a better understanding of the protocol, a great explanation can be found [here](https://www.digitalocean.com/community/tutorials/an-introduction-to-oauth-2). We need to go through this process every time because there isn't a database to store credentials. The OAuth protocol itself has the ability to retain access to the users accounts. These come in the form of either __authorization codes__ that can be saved and used to generate access tokens or a __refresh token__ that can be handed back with the access token to request a new access & refresh token pair. 

If a database were to exist, then upon signup, we would want to have the user authorize the application and then store either the __authorization code__ or __access token and refresh token__. Then, upon login, we would use the saved credentials to request access tokens for the session.


# Google Authorization
CloudBalance uses the Google's officially supported Node.js client library: [google-api](https://github.com/google/google-api-nodejs-client)

Before you can use the awesome [google API methods](https://github.com/google/google-api-nodejs-client/blob/master/apis/drive/v2.js), you must retrieve an access token from the user. This section describes the process by which CloudBalance retrieves and saves that token. 

### 1. Retrieve a CLIENT_ID, CLIENT_SECRET and REDIRECT_URL. 
* Go to the [Developer Console](https://console.developer.google.com/)
* Create a project
* In your project, go to 'APIs' under 'APIs & Auth' and enable Drive API and Drive SDK
* Go to Credentials, create a new Client ID, and save it (Client ID includes ID, SECRET, and REDIRECT
* Create and save a file 'drive.secret' under server/auth/secret
* In drive.secret, save the following: <br>
module.exports = { <br>
	'CLIENT_ID': 'YOURCLIENTID', <br>
	'CLIENT_SECRET': 'YOURCLIENTSECRET', <br>
	'REDIRECT_URL': 'THEREDIRECTURL(WILL BE EXPLAINED BELOW)' <br>
}

### 2. Generate an Authentication URL for the Consent Page

```javascript
var google = require('googleapis');
var OAuth2 = google.auth.OAuth2;

var oauth2Client = new OAuth2(CLIENT_ID, CLIENT_SECRET, REDIRECT_URL);

// generate a url that asks permissions for Google+ and Google Calendar scopes
var scopes = [
  'https://www.googleapis.com/auth/drive',
  'https://www.googleapis.com/auth/userinfo.profile'
];

var url = oauth2Client.generateAuthUrl({
  access_type: 'offline', // 'online' (default) or 'offline' (gets refresh_token)
  scope: scopes // If you only need one scope you can pass it as string
});
```
* Create a new oauth2Client with the ID, SECRET, and URL you retrieved from the last step.
* Create a URL with oauth2Client.generateURL and specify the scopes--the scopes determine what kind of access your require of the user once they sign in. You can specify the consent page back in the [Developer Console](https://console.developers.google.com/project), under 'Consent Screen' in 'APIs & Auth'
* Now, when you ask for a user to sign up, you direct them to that consent url, which, on success, should redirect the request to the callback specified in the REDIRECT_URL.

### 3. Retrieve and Save the Access Tokens
``` javascript
driveRouter.get('/callback', function(req, res){
  var code = req.query.code;
  oauth2Client.getToken(code, function(error, tokens) {
    if (error) {res.send(error)};
    var accessToken = tokens.access_token
    //either save the token to a database, or send it back to the client to save.
    //CloudBalance sends it back to the client as a json web token, and the client saves the token into sessionStorage
  });
});
```
* When the user is sent to the REDIRECT_URL, grab the code and use it with oauth2Client.getToken to retrieve the access token

###<a name="dropbox"></a>Dropbox Authorization