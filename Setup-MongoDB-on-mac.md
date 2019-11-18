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

