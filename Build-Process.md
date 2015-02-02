1. ```npm install -g bower gulp```

2. ```npm install``` from the **root** directory

3. ```bower install``` from the **public** directory

4. ```gulp``` from the **root** directory, then ```gulp watch```

5. copy all the certification and secret files into their respective **secrets** folders
  
  List of files in **server/secrets** folder:
   - cert.pem
   - key.pem

  List of files in **server/auth/secrets** folder:
   - jwt.secret
   - drive.secret
   - dropbox.secret

6. manually copy the ```bower_components``` folder into **dist**

7. ```nodemon app.js``` from the **server** folder

8. access the server locally through ```https://localhost:8000```. The "https" part of this is very important, since everything is served over https!
