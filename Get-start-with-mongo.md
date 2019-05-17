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

//Value change(from string to date) for a single document: 
`db.getCollection("feedbacks").update({ _id: ObjectId("5c6a8bcfce1454086fefb879") }, { $set: { "added_on": "18-02-2018" } })`

//Type change(from string to date) for a single document: 
`db.getCollection("feedbacks").update({ _id: ObjectId("5c6a8bcfce1454086fefb879") }, { $set: { "added_on": ISODate("2019-02-26T16:42:15.000+05:30") } })`

//Remove a field from current document:
`db.getCollection("feedbacks").update(`
	`{ _id: ObjectId("5c6a8bcfce1454086fefb879") }, `
	`{ $unset: { "added_on_time": 1 } }, { multi: false }`
`); `

//Remove a field from all documents:
`db.getCollection("feedbacks").update({}, { $unset: { "added_on_time": 1 }}, { multi: true }); `


//Add index

`db.getCollection("feedbacks").createIndex({ "L_id": 1 })`


***

`mongoimport --host <host_name> --username <user_name> --password <password> --db <database_name> --collection <collection_name> --file <input_file>`

`mongoexport --host <host_name> --username <user_name> --password <password> --db <database_name> --collection <collection_name> --out <output_file>`

->In Prod

`use admin`

`db.auth("muser", "mpwd#*:");`

`use ecol`

`sudo mongoexport --host 13.123.456.78 -u muser -p 'mpwd#*:' --authenticationDatabase admin --db ecol --collection users --out /var/www/Feb2019Data/users.json`

`sudo mongoimport --host 13.123.456.78 -u muser -p 'mpwd#*:' --authenticationDatabase admin --db ecol --collection users --file /var/www/Feb2019Data/users.json`

`sudo mongoimport --host 13.123.456.78 --port 27017 -u muser -p 'mpwd#*:' --authenticationDatabase admin --db ecol --collection users --file /var/www/Feb2019Data/users.json`

->In localserver

`sudo mongoexport -db dbName --out /var/qapro/`

`sudo mongoexport -db dbName -c allocations -out /var/qapro/`

->In local sys

`sudo mongoexport --db newdb -c restaurants --out newdbexport.json`

`sudo mongoimport --db newdb --collection restaurants --file primer-dataset.json`

***

# **# ==>INSERT**
-> `db.users.save({"login_id" : "admin@gmail.com", "password" : "a0$EF.WctT0SEK8A9KKY7GX/esm5PraghxScAGZc7RrzH8Onrxhj449a", "full_name" : "SITE ADMIN", "user_type" : 1, "saltSecret" : "", "is_active" : 1, "is_login" : false, "added_on": ISODate("2019-05-13T17:01:30.131+05:30"), "longitude": "77.27652439714697", "latitude": "28.672528043013987"})`

-> Insert with sub-documents

->Insert multiple records



***

# **# ==>UPDATE**

->Update a single record's single column with single condition

->Update multiple columns of a single document

->Update multiple columns of multiple documents over multiple condition

->Update sub-document

->Update single sub-sub-document of Array/Object type

`db.allocations.update({ _id: ObjectId("5c6d456cd675f4265c06fe2a") },`
    `{ $set: { "zone_list.0.state_list.0.location_list.0.task_list.0.loan_accounts_assigned.0.reso_status": "UNRESO1" } })`

->Update multiple sub-sub-document of Array/Object type

`db.users.update(`
    `{$and: [{"for_the_month": 2}, {"for_the_year": 2019}]},`
    `{ $set: `
        `{ "zone_list.0.state_list.0.location_list.0.task_list.0.loan_accounts_assigned.0.col1": "UNRESO1" ,`
         `"zone_list.0.state_list.0.location_list.0.task_list.0.loan_accounts_assigned.0.col2": "abc",`
         `"zone_list.0.state_list.0.location_list.0.task_list.0.loan_accounts_assigned.0.col3": "def",`
         `"zone_list.0.state_list.0.location_list.0.task_list.0.loan_accounts_assigned.1.col1": "pqr" ,`
         `"zone_list.0.state_list.0.location_list.0.task_list.0.loan_accounts_assigned.1.col2": "mno",`
         `"zone_list.0.state_list.0.location_list.0.task_list.0.loan_accounts_assigned.1.col3": "suv" }`
`})`


***

# **# ==>DELETE**

//delete all documents whose one field value is blank(latitude: '')

`db.feedbacks.deleteMany({latitude: ''})`

//delete all documents whose one column value matches with the provided value

//delete a particular document
`User.findByIdAndRemove({_id: mongoose.Types.ObjectId(req.params._id)}, (err, doc) => {`
	`if(err) res.status(202).send({ "status": 202, "message": "Please try again."});`
	`else res.status(200).send({ "status": 200, "message": "Record deleted successfully."});`
`});`

//delete a sub-document

//delete a sub-sub-document in object list / array list

//delete all documents in a collection 
`Product.remove({}, function(err, obj) {`
	`if (err)  console.log( err);`
	`//else console.log(obj.result.n + " document(s) deleted");`
	`else console.log( " document(s) deleted");`
`});`

***

# **# ==>SELECT**

// 
`db.feedbacks.find(`
    `{$and: [`
        `{promise_date: {$eq: ISODate("1970-01-01T00:00:00.000Z")}}, `
        `{added_on: {$ne: ISODate("1970-01-01T00:00:00.000Z")}}`
    `]},`
    `{_id: 0, latitude: 0, longitude: 0, added_on_time: 0}`
`)//{added_on: {$ne: {$gte: ISODate("2019-02-01T00:00:00.000Z"), $lt: ISODate("2019-03-01T00:00:00.000Z")}}}`

`db.users.aggregate([`
	`{ $match: { "added_on": ISODate("2019-04-01T00:00:00.000Z")}},`
	`{ $project: {"_id": 0, "full_name": 1, "login_id": 1}}`
`])`

`db.users.aggregate([`
	`{ $match: { "user_type": 2 }},`
	`{ $match: { "added_on": {$gte: ISODate("2019-03-01T00:00:00.000Z"), $lt: ISODate("2019-04-01T00:00:00.000Z")}}},`
	`{ $project: {"_id": 0, "added_on": 1, "login_id": 1 }}`
`])`

`db.feedbacks.aggregate([`
	`{ $match: { "login_id": "abcd@gmail.com" }},`
	`{ $match: { "added_on": ISODate("1970-01-01T00:00:00.000Z")}},`
	`{ $project: { "_id": 0, "added_on": 1, "L_id": 1, "login_id": 1, "user_pkId": 1 }},`
	`{ $sort: {"L_id" : 1}}`
`])`
`db.users.aggregate([`
	`{ $match: { "user_type": 1 }},`
	`{ $project: { "_id": 0, "added_on": 1, "is_login": 1 }}`
`])`
