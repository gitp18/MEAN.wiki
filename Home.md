**Pre-requisites:**
Install A. Node, B. MongoDB, C. Angular.

# **1. How to execute (ready-to-go)code sample, got from github?**

Download/clone the copy the codebase. 

`git clone -b master https://gitlab.com/abc-user/pqr-project.git`

In the project root directory execute `npm install` to get the node_modules into your project folder. [Note: you can delete all the ^ symbol in the package.json file to get the exact version of the npm modules. Else the latest version of the corresponding node modules will be imported.]
Create the database and import the schema.

Now execute `npm app.js` / `npm index.js`, mentioned accordingly.


# 2. Write it from the scratch

Create "Node" directory for the controller and model part, inside your project folder, "MEAN".


A. Inside MEAN/Node : `npm init`<- create your package.json

`npm install express nodemon body-parser cors --save`

OR 

`npm install --save express@2.12.23 express-validator@4.01.14 body-parser@4.28.6`

 Get latest version from `https://www.npmjs.com/`

Note: flag
-> `-D`(equivalent to using `--save-dev`): in your project locally by using 

-> `-g` (`--global`): globally

-> Now start your NodeJs application: `node index.js` <-

You can also follow the below to execute your application in watchmode:

MEAN/Node/package.json: script:{ `"start": nodemon index.js`

`npm start` <-


B. Install Angluar CLI via `npm` :
   
    i. `$ npm install -g @angular/cli` or `npm install @angular/cli@latest` -> for latest version

    ii. `npm install -g @angular/cli@wished.version.here` -> for a particular version

        `npm -g install @angular/cli@8.*` -> For ^8.0.0

        `npm install -g @angular/cli@8.3.19`

Note: No longer angular-cli but angular/cli now.

Note: By default, the CLI use the local Angular-CLI rather than the globally installed one, so you can still use the latest version elsewhere.

`npm install @angular/{common,compiler,compiler-cli,core,forms,http,platform-browser,platform-browser-dynamic,platform-server,router,animations}@latest`

-> How to uninstall Angular:

`npm uninstall -g @angular/cli`

`npm cache clean` or `npm cache verify`

Create Angular application Inside MEAN: 

    i. `ng new Angular` or 
    
    ii. `ng new Angular --skip-tests true`
    
    iii. ``

`cd Angular`

MEAN/Angular>`ng serve` OR `ng serve --host 127.0.0.1 --port 4200`

             `ng serve -o` [execute the application in your default browser]

             code . [code<space>dot  <- To open the code in the visual studio]
            
             `ng serve --ssl true` <- for https://localhost:4200

            
How to generate `dist`?

`ng build --prod --env=prod` -> points to environment.prod.ts 

`ng build --prod` -> points to environment.ts 

`ng build --prod --base-href /sub-dir/` -> in base href in scr/index.html will be /sub-dir

How to serve(execute) Angular from it's build (i.e dist directory)? Also how to execute Angular on your machine ip and localhost simultaneously?

`npm i -g http-server --save`

`http-server ./dist/wrklendkrt`

Now in the browser `http://127.0.0.1:8080`
            

MEAN/Angular>`ng g c user`

MEAN/Angular>`ng g c user/listUser --spec false --flat true`

[src/app/user/list-user.component.html|.ts|.css and src/app/app.module.ts is updated]

MEAN/Angular>`ng g c user/createUser --spec false --flat true` 

[src/app/user/create-user.component.html|.ts|.css and src/app/app.module.ts is updated]


MEAN/Angular/src/app/user>`ng g c sign-up` [for child-component sign-up]

MEAN/Angular/src/app/user>`ng g c forget-password` [for child-component forget password]


->How to create a service in Angular

step1: Create the service

create "service" folder inside Angular/src/app and then Inside MEAN/Angular/src/app/service>`ng g s user` to create generate new service, `user.service.ts`

step2: Register the service

create the model class inside Angular/src/app/service>`ng g class user --type=model`

1. <router-outlet></router-outlet> inside MEAN/Angular/src/app/app.component.html

2. <router-outlet></router-outlet> inside MEAN/Angular/src/app/user/user.component.html

3. 






https://github.com/CodAffection/MEAN-Stack-User-Registration---Back-End

https://github.com/CodAffection/MEAN-Stack-User-Registration-Front-End