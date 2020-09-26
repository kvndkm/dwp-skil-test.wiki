# Welcome to the dwp-skil-test wiki!

## Instructions to run this project and access the Swagger
* download the project
* In home directory run the below command to install npm libraries
>  npm install
* Run either one of below commands to start the server
> nodemon
or
> npm start
* Open Swagger @ http://localhost:3000/api
* If you set PORT environment variable and restart your app, then accordingly your own port can be used in the URL.

## Instructions to run app on Docker
* Install Docker on your desktop and run below commands to perform docker build and run the application
> docker build -t <your docker user id>/node-web-app .

> docker run -p 8080:8080 -d <your docker user id>/node-web-app
* Open Swagger @ http://localhost:8080/api
