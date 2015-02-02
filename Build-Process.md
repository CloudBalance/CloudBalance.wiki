1. ```npm install``` from the root directory
2. ```bower install``` from the public directory
3. ```npm install gulp gulp-browserify gulp-concat react reactify``` from the root directory
4. ```gulp``` from the root directory, then ```gulp watch```
5. ```nodemon app.js``` from the server folder
6. copy all the certification files into secrets
7. manually copy the ```bower_components``` folder into ```dist```
8. access the server locally through ```https://localhost:8000```. The "https" part of this is very important, since everything is served over https!

List of files in server/secrets folder:
 - cert.pem
 - key.pem

List of files in server/auth/secrets folder:
 - jwt.secret
 - drive.secret
 - dropbox.secret