#Dropbox API

##Dropbox Authorization

Dropbox authorization uses the [Dropbox Core API](https://www.dropbox.com/developers/core/docs#oa2-authorize) to retrieve access tokens. There are two ways of retrieving access tokens with the OAuth2 protocol. One method is optimized for client-side authorization, the other is optimized for server-side authorization. We have chosen to use the server-side authorization flow.

The authorization flow looks the following:
 1. upon a request for __*'/auth/dropbox'*__, redirect to __*'https://www.dropbox.com/1/oauth2/authorize'*__
 2. After the user authorizes our application there, their server will redirect the user back to our server, along with the authorization code. The url we are redirected back to is __*'/auth/dropbox/callback'*__. The request handler for this url has access to the authorization code. Currently, it immediately requests an access token using the `getToken` function. 'getToken' returns a promise for the token.

###Creating a dropbox.secret file

 1. Go to https://www.dropbox.com/developers/apps
 2. Click 'Create App' and then select 'Dropbox API App' and use the following settings:
    - 'What type of data does your app need to store on Dropbox?
     + 'Files and datastores'
    - 'Can your app be limited to its own folder?'
     + 'No My app needs access to files already on Dropbox'
    - 'What type of files does your app need access to?'
     + 'All file types'
 3. Specify the name of the app, accept the terms of service, and create the app.
 4. Add the following urls to the OAuth redirect URIs:
   - https://localhost:8000/auth/dropbox
   - https://localhost:8000/auth/dropbox/callback
   - <domain name>/auth/dropbox
   - <domain name>/auth/dropbox/callback
 5. (Optional) Disallow **implicit grant**
 6. Create the **dropbox.secret** file using the App key and App secret that are generated:

```
module.exports = {
  'client_key' : '<App key>',
  'client_secret' : '<App secret>'
}
```

##Dropbox API

The Dropbox API is an abstraction over the Dropbox [Core API HTTP](https://www.dropbox.com/developers/core/docs) interface. The following functions are currently available:
 + [getFileDirectory](#getfiledirectory)
 + [getFileDirectories](#getfiledirectories)
 + [getUserInfo](#getuserinfo)

In order to use any of the functions, the access token needs to be passed in as the last parameter.

####<a name="getfiledirectory"></a>getFileDirectory(path, accessToken)

This function is a straight abstraction over [/metadata](https://www.dropbox.com/developers/core/docs#metadata) in the Core API. 

####<a name="getfiledirectories"></a>getFileDirectories(path, depth, accessToken)

This function uses `getFileDirectory` to retrieve all files and sub-directories starting from __path__.

The __depth__ parameter specifies the breadth of the retrieval and must be equal to or greater than -1. 

A __depth__ of **0** retrieves the contents of the specified __path__ but does not retrieve any of the contents of the folders at __path__. 

A __depth__ of **-1** retrieves all the contents of all sub-directories.

####<a name="getuserinfo"></a>getUserInfo(accessToken)

This function is a straight abstraction over [/account/info](https://www.dropbox.com/developers/core/docs#account-info) in the Core API. 