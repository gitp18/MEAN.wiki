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

How to drop collection :  `db.collection_name.drop()`

How to drop database :  `db.dropDatabase()`

// How to authenticate admin
`use admin`
`db.auth("muser", "mpwd#*:");`
`use ecol`


//rename a database: 

`db.copyDatabase('old_name', 'new_name');`
`use old_name`
`db.dropDatabase();`


//rename a field for all documents in a collection

`db.getCollection("users").update(`
    `{},`
    `{ $rename: { "access_key": "is_login" } },`
    `{ multi: true }`
`)`

//alter data type of a field for all the documents in a collection

`db.getCollection("users").update(`
    `{},`
    `{ $set: { "is_login": true } },`
    `{ multi: true }`
`)`

`db.getCollection("users").update(`
    `{ device_id: ''},`
    `{ $set: { "is_login": false } },`
    `{ multi: true }`
`)`


//delete all documents whose one field value is blank(latitude: '')

`db.feedbacks.deleteMany({latitude: ''})`


//Add index

`db.getCollection("feedbacks").createIndex({ "cl_contract_id": 1 })`


***

`mongoimport --host <host_name> --username <user_name> --password <password> --db <database_name> --collection <collection_name> --file <input_file>`

`mongoexport --host <host_name> --username <user_name> --password <password> --db <database_name> --collection <collection_name> --out <output_file>`


`sudo mongoexport --host 13.123.456.78 -u muser -p 'mpwd#*:' --authenticationDatabase admin --db ecol --collection users --out /var/www/Feb2019Data/users.json`

`sudo mongoimport --host 13.123.456.78 -u muser -p 'mpwd#*:' --authenticationDatabase admin --db ecol --collection users --file /var/www/Feb2019Data/users.json`


***

# **# ==>INSERT**
-> `db.users.save({"login_id" : "admin@gmail.com", "password" : "a0$EF.WctT0SEK8A9KKY7GX/esm5PraghxScAGZc7RrzH8Onrxhj449a", "full_name" : "SITE ADMIN", "user_type" : 1, "saltSecret" : "", "is_active" : 1, "is_login" : false, "added_on": ISODate("2019-05-13T17:01:30.131+05:30"), "longitude": "77.27652439714697", "latitude": "28.672528043013987"})`

->

***

# **# ==>UPDATE**


***

# **# ==>DELETE**


***

# **# ==>SELECT**

