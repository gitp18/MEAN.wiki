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







https://github.com/CodAffection/MEAN-Stack-User-Registration---Back-End

https://github.com/CodAffection/MEAN-Stack-User-Registration-Front-End