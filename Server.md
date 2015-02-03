###Overview

The server is built using express 4.0. Routing is handled using express routers.

Run the server by executing the command `node app.js` in the **server** directory.

###Server Structure

The server directory contains five main folders:
 + [account](#account)
 + [api](#api)
 + [auth](#auth)
 + [externalAPI](#externalAPI)
 + [secrets](#secrets)

and two files:
 + [app.js](#appjs)
 + [app-config.js](#appconfigjs)

####<a name="account"></a>Account

The **Account** folder contains code that handles local authorization. 

The routers in this folder handle all urls going to __*/auth/**__.

Currently, the only routing it handles is __*/account/login*__, which then redirects to __*/auth/drive*__

####<a name="api"></a>API

The **API** folder contains the code that the browser client uses to interact with the server.

The router in this folder handles all urls going to __*/api/**__.

Currently, we are one v1 of our own api, so the api calls should go to __*/api/1/**__.

The router handling v1 of our api is stored in __*/server/api/1*__.

For more information, go to a more specific wiki.

List of 3rd party APIs:
 + [[Dropbox API|Dropbox API]]
 + [[Google Drive API|Google Drive API]]

####<a name="auth"></a>Auth

The **Auth** folder contains code for handling authentication with the 3rd party APIs, such as Dropbox and Google Drive. This code is responsible for retrieving and storing authorization codes and access tokens from the 3rd parties. 

The router in this folder handles all urls going to __*/auth/**__.

For more information, go to the [[Authorization|Authentication/Authorization Flow]] wiki.

####<a name="externalAPI"></a>ExternalAPI

The **ExternalAPI** contains code to abstract the 3rd party API requests. It may be possible to replace these files with pre-built 3rd party libraries, but any time you want to execute requests to the resource providers, put your code in here.

This code is required by the [API](#api) router for use with the client-server api routing.

The structure of externalAPI follows these rules:
 - each 3rd party API has its own folder.
 - the name of the API file is '\<3rd-party-name\>-api-v\<version-number\>.js' where the \<version-number\> is the version number of the 3rd party API.

####<a name="secrets"></a>Secrets

The **Secrets** folder contains any keys and certs used by the server. Currently it should contain a __*key.pem*__ and __*cert.pem*__ file, which are used to serve up the web app over https.

####<a name="appjs"></a>App.js

This file starts the server. It's pretty much boilerplate code. Uninteresting. If you want to change the port number, this is the file to do so.

####<a name="appconfigjs"></a>App-config.js

This is the root express request handler function. All requests to the server are directed through here.

