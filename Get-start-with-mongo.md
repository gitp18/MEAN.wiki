**# ==>Getting started MongoDB**

`mongod`<- to start the mongo server And then `mongo`<- in a separate console to get mongo console

`show dbs`<-

`use crud1`<-

`db.createCollection('employees');`<-

`db.employees.insert({name:'Ipsita',position:'Developer',office:'India',salary:1200000});`<-

`db.listCollections`<-  ||  `db.getCollectionInfos()`

How to show the database name, number of collection and documents in the database: db.stats()<-
list of all collections for current database: show collections<-  ||  db.getCollectionNames()<-

How to save / update a document: `db.<collectionName>.save({"_id": new ObjectId("jhgsdjhgdsf"), field1: "value", field2: "value"});`

How to retrieve all records of a collection: `db.<collectionName>.find();`

How to check how many documents are present in a collection: `db.<collectionName>.count();`


Note:

How to drop collection :  `db.collection_name.drop()`

How to drop database :  `db.dropDatabase()`

How to rename a database: `db.copyDatabase('old_name', 'new_name');`

`use old_name`

`db.dropDatabase();`


