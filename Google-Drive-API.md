CloudBalance uses the Google's officially supported Node.js client library: [google-api](https://github.com/google/google-api-nodejs-client)

# Google Authorization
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


# Making Valid Google API Requests
Now that the access token has been stored securely, making requests to the google api is easy as pie!

In order to use the [google API methods](https://github.com/google/google-api-nodejs-client/blob/master/apis/drive/v2.js) you will need to configure a few things:
1. Require the google-api and OAuth2Client
```javascript
var google = require('googleapis');
var OAuth2 = google.auth.OAuth2;
var oauth2Client = new OAuth2(secrets.CLIENT_ID, secrets.CLIENT_SECRET, secrets.REDIRECT_URL);
```
2. Create the drive service client and configure it to use the OAuth2 Client for authorization
```javascript 
var drive = google.drive('v2');
google.options({ auth: oauth2Client });
```
3. Lastly, set the credentials of the OAuth2 Client to make valid Google API requests
```javascript
oauth2Client.setCredentials({
  access_token: accessToken
});
```

And there you go, you should be able to use all the google drive api methods [here](https://github.com/google/google-api-nodejs-client/blob/master/apis/drive/v2.js)!