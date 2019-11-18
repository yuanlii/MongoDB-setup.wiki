## Install via homebrew
add the custom tap:
```shell
brew tap mongodb/brew
```
install homebrew:
```
brew install mongodb-community
```

start mongoDB community server:
```
$ brew services start mongodb-community
```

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






