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


B. Inside MEAN: 

    i. ng new Angular or
    
    ii. ng new Angular --skip-tests true

cd Angular

MEAN/Angular>ng serve

             ng serve --host 127.0.0.1 --port 4201 [To execute in the browser]

             ng serve -o [execute the application in your default browser]

             code . [code<space>dot  <- To open the code in the visual studio]


MEAN/Angular>ng g c user

MEAN/Angular>ng g c user/listUser --spec false --flat true [src/app/user/list-user.component.html|.ts|.css 

                                                            and src/app/app.module.ts is updated]

MEAN/Angular>ng g c user/createUser --spec false --flat true [src/app/user/create-user.component.html|.ts|.css 

                                                            and src/app/app.module.ts is updated]


MEAN/Angular/src/app/user>ng g c sign-up [for child-component sign-up]

MEAN/Angular/src/app/user>ng g c forget-password [for child-component forget password]

->How to create a service in Angular

step1: Create the service

create "service" folder inside Angular/src/app and then Inside MEAN/Angular/src/app/service>ng g s user to create generate new service, user.service.ts

step2: Register the service

create the model class inside Angular/src/app/service>ng g class user --type=model

       1. <router-outlet></router-outlet> inside MEAN/Angular/src/app/app.component.html

       2. <router-outlet></router-outlet> inside MEAN/Angular/src/app/user/user.component.html

       3. 






https://github.com/CodAffection/MEAN-Stack-User-Registration---Back-End

https://github.com/CodAffection/MEAN-Stack-User-Registration-Front-End