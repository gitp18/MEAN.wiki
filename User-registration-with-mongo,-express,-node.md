Steps to start a project

1. Get your package.json
i. For backend
UserREgistration/Node>npm init
[entry point : (index.js) app.js
test command : nodemon app.js]

ii. For front end
UserRegistration/Angular>npm init

2. Get your node_modules
i. For backend
UserRegistration/Node>npm i --save express mongoose body-parser bcryptjs cors

ii. For frontend

3. Set your project env
i. keep the various congiguration's values(s.a port, db uri) for developement and production env inside UserRegistration/Node/config/config.json
ii. fetch those inside UserRegistration/Node/config/config.js
iii. finally get the settings inside the entry point(here app.js)

4. Get your database ready and Connect to mongoose
i. In mongoose cli
db<-
show dbs<-
use userRegistration<-
ii. Inside UserRegistration/Node/models/db.js
Connection code to db 
And require the db.js in the entry point, i.e. UserRegistration/Node/app.js
iii. Check for the correct connection establishment
node app.js<-  ==> Success message for mongodb connection

5. i. Connect to express, ii. configure application middleware, iii. start the server with error handling call back iv. execute and check
i. const express = require('express');
   var app =  express();
ii. app.use(bodyParser.json());
    app.use(cors());
iii. app.listen(port, ()=>console.log('Error msg'));
iv. node app.js

6. Get your collection ready
i. create the mongoose model UserRegistration/Node/models/user.model.js
include 'mongoose' and define your user's schema there
var userSchema = new mongoose.Schema({........});
In order to execute the user.model.js we have to include it inside db.js
require('./user.model');

ii.db.createCollection('users');<-
db.users.insert({name:'Ipsita',position:'Developer',office:'India',salary:1200000});<-

7. Get your controller ready
UserRegistration/Node/controllers/user.controller.js
