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

Also : https://www.tutorialspoint.com/mongodb/mongodb_environment.htm

https://www.guru99.com/node-js-mongodb.html




**# ==>Getting started MongoDB**

db<-

show dbs<-

use crud1<-

db.createCollection('employees');<-

db.employees.insert({name:'Ipsita',position:'Developer',office:'India',salary:1200000});<-

db.listCollections<-  ||  db.getCollectionInfos()

How to show the database name, number of collection and documents in the database: db.stats()<-
list of all collections for current database: show collections<-  ||  db.getCollectionNames()<-

How to save / update a document: db.<collectionName>.save({"_id": new ObjectId("jhgsdjhgdsf"), field1: "value", field2: "value"});

How to retrieve all records of a collection : db.<collectionName>.find();

How to check how many documents are present in a collection: db.<collectionName>.count();


Note:

How to drop collection :  db.collection_name.drop()

How to drop database :  db.dropDatabase()

How to rename a database:

db.copyDatabase('old_name', 'new_name');

use old_name

db.dropDatabase();
