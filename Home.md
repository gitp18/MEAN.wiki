**Pre-requisites:**
Install A. Node, B. MongoDB, C. Angular.

# **1. How to execute (ready-to-go)code sample got from github?**

Download/clone the copy the codebase. In the project root directory execute "npm install" to get the node_modules into  your project folder. [Note: you can delete all the ^ symbol in the package.json file to get the exact version of the npm modules. Else the latest version of the corresponding node modules will be imported.]
Create the database and import the schema.

Now execute npm app.js or index.js, which ever is the mentioned one.

# 2. Write it from the scratch

Create "Angular" directory for the front view part and "Node" for the controller and model part, inside your project folder, "MEAN".
A. Inside MEAN/Node : npm init<- create your package.json
 npm i express nodemon body-parser cors --save
MEAN/Node/package.json: script:{ "start": nodemon index.js
npm start

B. Inside MEAN: ng new Angular
cd Angular
ng serve / ng serve --host 127.0.0.1 --port 4201 
ng g c user
Inside MEAN/Angular/user : ng g c sign-up [for child-component sign-up]
ng g c sign-up [for child-component forget password]

create service folder inside app. Inside Angular/src/app/service: ng g s user
create the model class inside Angular/src/app/service: ng g class user --type=model


https://github.com/CodAffection/MEAN-Stack-User-Registration---Back-End

https://github.com/CodAffection/MEAN-Stack-User-Registration-Front-End