### Required Technology
- Node.js (version >= 6)
- NPM (version >= 3)
- MongoDB (version >= 3.2)

### Node.js
#### Installation
**Ubuntu**
```bash
sudo apt-get install nodejs
```
Note: In order to run nodejs, run the command nodejs.  If you want to set up an alias so that you can simply run the command node instead of nodejs, add this line to the file ```~/.bash_aliases```, ```alias node="nodejs"```

**Mac**
```bash
brew install node
```
**Note:** once installed, run the command ```brew update && brew upgrade node && npm install -g npm```.  This will make sure that your version of node and npm are up to date.

**Windows**

Download Node.js from their website at [Node.js](https://nodejs.org/en/)

### Node Package Manager (NPM)
#### Installation
**Ubuntu**
```bash
sudo apt-get install npm
```
**Note:** once installed run the command ```npm install -g npm``` to ensure npm is up to date.

**Mac**

It should have been installed via ```brew install node```

**Windows**

It should have been installed along with Node.js

### MongoDB
#### Installation
**Ubuntu**
```bash
sudo apt-get install mongodb
```

**Mac**
```bash
brew install mongodb
```

**Note for Mac and Ubuntu:** once you have installed MongoDB you will need to create the directory /data/db in the root directory of your computer.  This is the default location for where your databases will be stored. Once you have that directory created, run the command ```sudo mongod``` this will start the mongodb daemon process that will allow you to interact with your mongodb databases. To my knowledge, you shouldn't have to run this every time (I don't).

**Windows**

You can install MongoDB via their website at [MongoDB](https://www.mongodb.com/download-center#community).  This should be correct but I have not tested it myself.

### Hive
Once these technologies have been installed and setup we can now perform the setup for running out application.

#### Installation
First step is to make sure that you have cloned the repo to your computer.

After you have cloned the repository, open up the package.json and make sure that the following modules are listed within the "dependencies" section of the package.json file:
```JavaScript
"@onehilltech/blueprint": "^1.1.1",
"@onehilltech/blueprint-mongodb": "^0.9.1",
"chai": "^3.5.0",
"mocha": "^3.1.2",
"superagent": "^2.3.0",
"supertest": "^2.0.1"
```
**Note:** this list of dependencies is from 1/2/2016.

With those modules within your package.json, move to the root directory of your project and run the command: ```npm install```.  This will install those modules on your computer.

Once the dependencies are install you should be good to run the application.  To start the application run the command ```npm start``` or ```node ./app```.