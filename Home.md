**# 1. Steps for the pre-requisites:**
Install A. Node, B. MongoDB, C. Angular.

**B. How to install MongoDB and get it work in Window System:**
1. Browse https://www.mongodb.com/download-center/community and Download MongoDB and then install it.

2. First add location of MongoDB's bin folder to PATH env variable. This is required because it is the place where mongod.exe is stored. For example, if MongoDB 4.0 is in your Program Files, add "C:\Program Files\MongoDB\Server\4.0\bin" to PATH for all system users. Then try using :
mongod --version

3. How to get mongo Shell and Connect to MongoDB
Open a terminal window (or a command prompt for Windows) and go to your <mongodb installation dir>/bin directory:
cd <mongodb installation dir>/bin   i.e. cd C:\Program Files\MongoDB\Server\4.0\bin
mongo <-

4. Where does the databases get saved (the way mysql saves inside C:\xampp\mysql\data)?
C:\Program Files\MongoDB\Server\4.0\data

5. The official manual: https://docs.mongodb.com/manual



# **2. How to execute code sample got from github?**

Download/clone the copy the codebase. In the project root directory execute "npm install" to get the node_modules into  your project folder. [Note: you can delete all the ^ symbol in the package.json file to get the exact version of the npm modules. Else the latest version of the corresponding node modules will be imported.]
Create the database and import the schema.

Now execute npm app.js or index.js, which ever is the mentioned one.



Node:

npm i -g nodemon -save

npm start




**# ==>Getting started MongoDB**

db<-

show dbs<-

use crud1<-

db.createCollection('employees');<-

db.employees.insert({name:'Ipsita',position:'Developer',office:'India',salary:1200000});<-

db.listCollections<-  ||  db.getCollectionInfos()


Note:

How to drop collection :  db.collection_name.drop()

How to drop database :  db.dropDatabase()

How to rename a database:

db.copyDatabase('old_name', 'new_name');

use old_name

db.dropDatabase();
