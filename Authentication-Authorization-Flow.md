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

###Client Key and Secrets

The __*/auth*__ directory contains a __*/secrets*__ folder that is used to store the client keys and secrets. Each 3rd party OAuth flow references a __'X.secret'__ file that stores their client key and secret. Refer to each specific API wiki on how to make the '.secret' file.

###Saving Access Tokens

Currently, in the callback function of each 3rd party authorization flow, a function called `tokenSaverMaker' in the __auth-helper.js__ file is used to save the access token to the browser client.

`tokenSaverMaker` is a function that dynamically generates a html page with a script that saves the token in [sessionStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window.sessionStorage) and then sets the window.location of the browser in order to redirect the client. We chain together 3rd party authorizations in this way. Once an access token has been saved, we immediately redirect to initiate the next 3rd party authorization process. After saving the final 3rd party access token, we redirect to the home page '/'.

###<a name="googledrive"></a>Google Drive Authorization

Go to [[Google Drive API|Google Drive API]] for more information.

###<a name="dropbox"></a>Dropbox Authorization

Go to [[Dropbox API|Dropbox API]] for more information.