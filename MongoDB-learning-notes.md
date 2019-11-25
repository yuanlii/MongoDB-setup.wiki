## Install via homebrew
add the custom tap:
```shell
brew tap mongodb/brew
```
install homebrew:
```
brew install mongodb-community
```

To run MongoDB (i.e. the mongod process) as a macOS service, issue the following:
```
$ brew services start mongodb-community
```

Similarly, if you want to stop MongoDB community server:
```
$ brew services start mongodb-community
```
__my understanding__: `brew services start ...` 的作用相当于`mongod` (start mongo daemon)，用来start server vs. `mongo`用来进入mongo shell

### issue: Connect MongoDB on Mac OS X Catalina
If you have Mac and updated to Catalina than the root folder is no longer writable. Need to change the directory somewhere else. See [stack overflow post](https://stackoverflow.com/questions/58034955/read-only-file-system-when-attempting-mkdir-data-db-on-mac)

```
mongod --dbpath=/Users/user/data/db
```
e.g., --dbpath in my case will be `/Users/yuanli/data/db`
Need to create a folder using `mkdir` command first, and grant permission to the folder:
```shell
$ mkdir /Users/yuanli/data/db
```
Make sure that you have a read and write permission on that directory:
```shell
$ sudo chown `id -u` /Users/yuanli/data/db
```
Then you can enter the following command to get into mongo shell:
```shell
$ mongo
```
*can see stack overflow post - [link](https://stackoverflow.com/questions/20383440/connect-failed-mongo-db-on-mac-osx)

* official documentation - [Install MongoDB Community Edition on macOS](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/#troubleshooting-checksumerror)

* More references:
  * Can also try MongoDB Atlas for cloud database - [link](https://docs.mongodb.com/cloud/)
  * [homebrew MongoDB](https://github.com/mongodb/homebrew-brew)


### MongoDB shell command
check which database you are currently using:(default as `test` database)
```
> db
test
```

switch database:
```
> use learning_mongo
switched to db learning_mongo
```
show database:
```
> show dbs
admin   0.000GB
config  0.000GB
local   0.000GB
```
Only when the first document is added to the database currently using (`learning_mongo` in this case), can we see the `learning_mongo` database listed under `show dbs` command)

So go ahead and create a document in the current database using:
```
> db.cars.insert({"make":"Subaru"})
WriteResult({ "nInserted" : 1 })
```

The will display the `learning_mongo`db:
```
> show dbs
admin           0.000GB
config          0.000GB
learning_mongo  0.000GB
local           0.000GB
```

then can show collections listed under the database:
```
> show collections
cars
```

* MongoDB 层级: database >> collections

MongoDB 底层是用javascript写的，可以在shell里type in javascript去interact with the shell, e.g, add 1000 numbers to database:
```
> for (i=0;i<1000;i++) {
... db.numbers.insert(
... {"number":i}
... )
... }
WriteResult({ "nInserted" : 1 })
```
After add numbers to database, check the collections and size of numbers:
```
> show collections
cars
numbers
> db.numbers.count()
1000
```
* 每次用`db.[collection_name].insert()`，若collection原本不存在，则会create 一个new collection, 然后insert document

Use db.[collection].find({'field':XX}) to search for data:
```
> db.numbers.find({'number':1})
{ "_id" : ObjectId("5dd31a28266dcaa690d7ab68"), "number" : 1 }
```
more commands:
```
> db.numbers.find({'number':1}).explain("executionStats")
```

If you need to search a single piece of data from a very large dataset, you may create an index, and try to find it directly instead of scanning through the entire dataset:
```
> db.numbers.createIndex({number:1})
```
Then you can do command again to check the query plan:
```
> db.numbers.find({'number':1}).explain("executionStats")
```
*This could be extremely helpful especially when the dataset is very large.

### Load data to MongoDB
First cd directory to where your data is stored. Then execute the following command:
```
$ mongoimport --db learning_mongo --collection tours --jsonArray --file tours.json
2019-11-18T15:02:41.169-0800    connected to: mongodb://localhost/
2019-11-18T15:02:41.208-0800    29 document(s) imported successfully. 0 document(s) failed to import.
```
Go inside mongoDB shell again to check the loaded data:
```
> use database;
```
```
> show collections;
```
Again check the size of the loaded documents:
```
> db.[collection_name].count()
```
Can also find the information you are looking for by using `db.find()`:
```
> db.tours.find({"tourTags":"hiking"})
```

### Mongo Shell Operations

Use `db.[collection].insert({...})` to insert data into collection, e.g.,
```
> db.tours.insert(
... {"tourName":"The wine of Santa Cruz",
... "tourLength": 3,
... "tourTags":["wine","Santa Cruz"]})
WriteResult({ "nInserted" : 1 })
```
1. MongoDB supports modification of the entire documents, or just a subset of documents. If want to add a field for just a subset of documents using:
```
db.[collection].update({..},{$set:{..}})
```
e.g., (create a brand new field)
```
> db.tours.update({"tourName":"The wine of Santa Cruz"}, {$set:{"tourRegion":"Central Coast"}})
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.tours.find({"tourName":"The wine of Santa Cruz"})
{ "_id" : ObjectId("5dd325de266dcaa690d7af4f"), "tourName" : "The wine of Santa Cruz", "tourLength" : 3, "tourTags" : [ "wine", "Santa Cruz" ], "tourRegion" : "Central Coast" }
```
*no-SQL database like Mongo,每个data records可以有不同的fields => very flexible

2. If want to update to add more contents to existing fields, use
```
db.[collection].update({...})
```
e.g.,
```
> db.tours.update({"tourName":"The wine of Santa Cruz"},
... {
... $addToSet:{"tourTags":"broadwalk"}})
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
```
check the modified results:
```
> db.tours.find({"tourName":"The wine of Santa Cruz"})
{ "_id" : ObjectId("5dd325de266dcaa690d7af4f"), "tourName" : "The wine of Santa Cruz", "tourLength" : 3, "tourTags" : [ "wine", "Santa Cruz", "broadwalk" ], "tourRegion" : "Central Coast" }
```

Delete records from database using
```
db.[collection].remove({...})
```
e.g.,
```
> db.tours.remove({"tourName":"The wine of Santa Cruz"})
WriteResult({ "nRemoved" : 1 })
```
If want to get rid of the collection entirely, using db.[collection].drop(
```
> db.tours.drop()
true
```

More to read:
- MongoDB provides official documentation about the MongoDB shell operations: can check this [link](https://docs.mongodb.com/manual/reference/mongo-shell/)

### Simple indexing
Again, load json data into a collection in database.
Then examine the collection by doing a bit of finding:
```
> db.tours.find({"tourPackage":"Taste of California"}).explain("executionStats")
```
The command above will need to examine the entire documents in the collection, which can be less efficient if our collection is of very large scale. One alternative way is to create an index based on the collection, e.g,

```
> db.tours.createIndex({tourPackage:1})
{
        "createdCollectionAutomatically" : false,
        "numIndexesBefore" : 1,
        "numIndexesAfter" : 2,
        "ok" : 1
}
```

Check the statistics:
```
> db.tours.find({"tourPackage":"Taste of California"}).explain("executionStats")
{
        "queryPlanner" : {
                "plannerVersion" : 1,
                "namespace" : "learning_mongo.tours",
                "indexFilterSet" : false,
                "parsedQuery" : {
                        "tourPackage" : {
                                "$eq" : "Taste of California"
                        }
                },
                "winningPlan" : {
                        "stage" : "FETCH",
                        "inputStage" : {
                                "stage" : "IXSCAN",
                                "keyPattern" : {
                                        "tourPackage" : 1
                                },
                                "indexName" : "tourPackage_1",
                                "isMultiKey" : false,
                                "multiKeyPaths" : {
                                        "tourPackage" : [ ]
                                },
                                "isUnique" : false,
                                "isSparse" : false,
                                "isPartial" : false,
                                "indexVersion" : 2,
                                "direction" : "forward",
                                "indexBounds" : {
                                        "tourPackage" : [
                                                "[\"Taste of California\", \"Taste of California\"]"
                                        ]
                                }
                        }
                },
                "rejectedPlans" : [ ]
        },
        "executionStats" : {
                "executionSuccess" : true,
                "nReturned" : 4,
                "executionTimeMillis" : 2,
                "totalKeysExamined" : 4,
                "totalDocsExamined" : 4,
                "executionStages" : {
                        "stage" : "FETCH",
                        "nReturned" : 4,
                        "executionTimeMillisEstimate" : 0,
                        "works" : 5,
                        "advanced" : 4,
                        "needTime" : 0,
                        "needYield" : 0,
                        "saveState" : 0,
                        "restoreState" : 0,
                        "isEOF" : 1,
                        "docsExamined" : 4,
                        "alreadyHasObj" : 0,
                        "inputStage" : {
                                "stage" : "IXSCAN",
                                "nReturned" : 4,
                                "executionTimeMillisEstimate" : 0,
                                "works" : 5,
                                "advanced" : 4,
                                "needTime" : 0,
                                "needYield" : 0,
                                "saveState" : 0,
                                "restoreState" : 0,
                                "isEOF" : 1,
                                "keyPattern" : {
                                        "tourPackage" : 1
                                },
                                "indexName" : "tourPackage_1",
                                "isMultiKey" : false,
                                "multiKeyPaths" : {
                                        "tourPackage" : [ ]
                                },
                                "isUnique" : false,
                                "isSparse" : false,
                                "isPartial" : false,
                                "indexVersion" : 2,
                                "direction" : "forward",
                                "indexBounds" : {
                                        "tourPackage" : [
                                                "[\"Taste of California\", \"Taste of California\"]"
                                        ]
                                },
                                "keysExamined" : 4,
                                "seeks" : 1,
                                "dupsTested" : 0,
                                "dupsDropped" : 0
                        }
                }
        },
        "serverInfo" : {
                "host" : "Yuans-MacBook-Pro.local",
                "port" : 27017,
                "version" : "4.2.1",
                "gitVersion" : "edf6d45851c0b9ee15548f0f847df141764a317e"
        },
        "ok" : 1
}
```
You can see `"docsExamined" : 4` as compared to previously need to examine all documents in the collection, make it much efficient.

Use filter: only find tourPrice larger than 500 and tourLength larger than 3:
```
> db.tours.find({"tourPrice":{$lte:500},
... "tourLength":{$lte:3}})
```
小结：(...).explain("executionStats") 可以print出每步的execution statistics,特别留意`totalDocsExamined`,可以告诉你这个query的效率如何

Again, try to createIndex, instead of examining all documents:
```
> db.tours.createIndex({tourPrice:1, tourLength:1})
```
=> by using this command, only need to examine a small amount of documents
Q: 不太理解createIndex在做什么? --> 可以快速查找所需data
Most cases support single key and compound indices

### Add APIs for write requests in Hapi
#### Update one record: 
Example:
`index.js`:
```js
...
// Update a single tour
    {
        method: 'PUT',
        path: '/api/tours/{name}',
        handler: function(request, reply) {
            if (request.query.replace == "true") {
                request.payload.tourName = request.params.name;
                collection.replaceOne({"tourName":request.params.name}, request.payload, function(error, results) {
                    collection.findOne({"tourName":request.params.name}, function(error, results){
                        reply(results);
                    })
                })
            } else {
            // request.payload variables
            collection.updateOne({tourName:request.params.name},
                {$set:request.payload}, function(error,results) {
                    collection.findOne({"tourName":request.params.name}, function(error,results) {
                        reply(results);
                    })
                })
            }   
        }
    },
...
```

command line:
```
http PUT "http://localhost:8080/api/tours/Haha tour" tourBlurb="Chill out." replace==true
HTTP/1.1 200 OK
Connection: keep-alive
Date: Sun, 24 Nov 2019 23:41:49 GMT
Transfer-Encoding: chunked
cache-control: no-cache
content-encoding: gzip
content-type: application/json; charset=utf-8
vary: accept-encoding

{
    "_id": "5ddb106110c971d981840072",
    "tourBlurb": "Chill out.",
    "tourName": "Haha tour"
}
```
- `replace==true` means send as a param with the query --> 实现的结果是，除了tourName和tourBlurb, 其他都被replace了。

#### Delete one record
Need to connect to server by setting up the following in `index.js`:
```js
var MongoClient = require('mongodb').MongoClient,
    Hapi = require('hapi');

var url = 'mongodb://localhost:27017/learning_mongo'

var server = new Hapi.Server();
server.connection({
    port:8080
})
...
```
then can run `$ node index.js` in terminal window --> Connect MongoDB to 

index.js:
```js
// Delete a single tour
    {
        method: 'DELETE',
        path: '/api/tours/{name}',
        handler: function(request, reply) {
            collection.deleteOne({tourName:request.params.name},function(error, results) {
                    reply().code(204);
                }            
            )
        }
    },
```

command line:
```
 $ http DELETE "http://localhost:8080/api/tours/Haha tour"
HTTP/1.1 204 No Content
Connection: keep-alive
Date: Mon, 25 Nov 2019 00:06:20 GMT
cache-control: no-cache



 ~/Documents/repos/MongoDB-setup   master ?                                                               ✔  venv
 $ http "http://localhost:8080/api/tours/Haha tour"       
HTTP/1.1 200 OK
Connection: keep-alive
Date: Mon, 25 Nov 2019 00:06:29 GMT
cache-control: no-cache
content-length: 0
```

### Unique Indexes
start mongo server:
```
$ mongo
```
use specified db:
```
> use learning_mongo
```
remove current collections:
```
> db.tours.remove({})
```
and create unique index:
```
> db.tours.createIndex({"tourName":1},{unique:true})
```
the output from the terminal looks like:
```
{
        "createdCollectionAutomatically" : false,
        "numIndexesBefore" : 3,
        "numIndexesAfter" : 4,
        "ok" : 1
}
```

import data from json file:
```
$ mongoimport --collection tours --db learning_mongo --file tours.json --jsonArray
```
if following the steps above, will raise an error saying duplicate key:
```
2019-11-24T16:48:18.074-0800    connected to: mongodb://localhost/
2019-11-24T16:48:18.082-0800    continuing through error: E11000 duplicate key error collection: learning_mongo.tours index: tourName_1 dup key: { tourName: "Big Sur Retreat" }
2019-11-24T16:48:18.082-0800    28 document(s) imported successfully. 1 document(s) failed to import.
```
So, need to modify the json file to avoid duplicate keys, remove the imported collection again, and load the json data again.
terminal output looks like below:
```
2019-11-24T16:50:32.076-0800    29 document(s) imported successfully. 0 document(s) failed to import.
```
*recap: if want to get rid of the collection entirely, would use
```
db.[collection_name].drop()
```
then can import data freely~

### Tuning Mongo queries
query `tours` collection with specified `tourName`
```
> db.tours.find({},{tourName:1})
```
Listing more columns of the collections:
```
> db.tours.find({},{tourName:1, tourPrice:, tourLength:1, _id:0})
```
Use `.pretty()` to prettify the format:
```
> db.tours.find({},{tourName:1, tourPrice:1, tourLength:1}).pretty()
```
Can sort by `tourPrice` in descending order: `.sort({field_name:-1})`
```
> db.tours.find({},{tourName:1, tourPrice:1, tourLength:1}).pretty().sort({tourPrice:-1})
```
- positive 1 means to sort ASC

To get only the first record in results: `.limit(1)`
```
> db.tours.find({},{tourName:1, tourPrice:1, tourLength:1}).pretty().sort({tourPrice:-1}).limit(1)
```
Offset 20 records, and get the first record: using `.skip(k)`
```
> db.tours.find({},{tourName:1, tourPrice:1, tourLength:1}).pretty().sort({tourPrice:-1}).limit(1).skip(20)
```
find results matching a specified term:
```
> db.tours.find({"tourTags":"boating"})
```

can results less than or equal to XX and greater than or equal to XX: `$lte:XX, $gte:XX`
```
> db.tours.find({tourPrice:{$lte:1000,$gte:800}}).pretty()
```

## Text indices
First need to create index associated with the text fields:
```
> db.tours.createIndex({tourDescription:"text",tourBlurb:"text"})
```
Then need to search for records associated with "wine":
```
> db.tours.find({$text:{$search:"wine"}})
```

include a `textScore` field in terms of relevance:
```
> db.tours.find({$text:{$search:"wine"}},{score:{$meta:"textScore"}}).pretty()
```
sort by `textScore`:
```
> db.tours.find({$text:{$search:"wine"}},{score:{$meta:"textScore"}}).pretty().sort({score:{$meta: "textScore"}})
```

include more columns in the results:
```
> db.tours.find({$text:{$search:"wine"}},{score:{$meta:"textScore"},tourName:1}).pretty().sort({score:{$meta: "textScor
e"}})
{ "_id" : "A Week of Wine", "score" : 1.5392156862745099 }
{ "_id" : "Paso Robles Artesian Spring", "score" : 0.5151515151515151 }
{ "_id" : "Ski Lake Tahoe", "score" : 0.5051546391752577 }
```

Search for text fields by key word:
```
> db.tours.find({tourDescription:{$regex:/backpack/}}).pretty()
{ "_id" : "Haha tour" }
```

add `i` in `$regex` to ignore the case (so that upper case can be included in search results):
```
> db.tours.find({tourDescription:{$regex:/backpack/i}},{tourName:1}).pretty()
{ "_id" : "Haha tour" }
{ "_id" : "The Mt. Whitney Climbers Tour" }
```

## Model your schema
import json data to mongo:
```
 $ mongoimport --collection people --db learning_mongo --jsonArray people.json
```
and also load the movie data as `movies` collection:
```
$ mongoimport --collection movies --db learning_mongo --jsonArray movies.json
```
do a bit of search inside database:
```
> db.people.findOne({_id:"Brad Pitt"})
```

### What if want to mimic a SQL join function in Mongo?
- need to write some js codes to manually do that, e.g., include cast in movie
```
> var moviename="The Avengers"
> var movieobj=db.movies.findOne({_id:moviename})
> movieobj.cast = []
> var personArray = db.people.find({movies:moviename})
> personArray.forEach(function(person) { movieobj.cast.push(person) })  # iterate each person object and append to cast list
> movieobj
```

## Aggregation
get the count:
```
> db.tours.count({tourPackage:"Cycle California"})
``` 

group by and get sum for each group:
```
> db.tours.aggregate([{$group: {_id: '$tourPackage', count:{$sum:1}}}])
{ "_id" : "Taste of California", "count" : 4 }
{ "_id" : "Nature Watch", "count" : 3 }
{ "_id" : "Kids California", "count" : 3 }
{ "_id" : "Backpack Cal", "count" : 5 }
{ "_id" : "California Hot springs", "count" : 3 }
{ "_id" : "Cycle California", "count" : 3 }
{ "_id" : "Snowboard Cali", "count" : 3 }
{ "_id" : "California Calm", "count" : 3 }
{ "_id" : "From Desert to Sea", "count" : 2 }
```

get `average` and `count`info at the same time:
```
> db.tours.aggregate([{$group: {_id: '$tourPackage', average:{$avg:'$tourPrice'}, count: {$sum:1}}}])
```
save the output result to a collection named as 'prices':
```
> db.tours.aggregate([{$group: {_id: '$tourPackage', average:{$avg:'$tourPrice'}, count: {$sum:1}}},{$out:'prices'}])
```
then check `prices` collection:
```
> db.prices.find()
{ "_id" : "Cycle California", "average" : 3233.3333333333335, "count" : 3 }
{ "_id" : "Kids California", "average" : 716.6666666666666, "count" : 3 }
{ "_id" : "Snowboard Cali", "average" : 900, "count" : 3 }
{ "_id" : "From Desert to Sea", "average" : 275, "count" : 2 }
{ "_id" : "California Calm", "average" : 558.3333333333334, "count" : 3 }
{ "_id" : "Taste of California", "average" : 418.75, "count" : 4 }
{ "_id" : "Backpack Cal", "average" : 480, "count" : 5 }
{ "_id" : "California Hot springs", "average" : 916.6666666666666, "count" : 3 }
{ "_id" : "Nature Watch", "average" : 866.6666666666666, "count" : 3 }
```

more reference:
- [Mongo中文社区](http://www.mongoing.com/archives/2797)





















