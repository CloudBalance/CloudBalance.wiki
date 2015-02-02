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




# Making Valid Google API Requests
