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








