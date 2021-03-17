## Prerequisites
* Redis installed locally
  * For Mac OS: Use Homebrew
  * For Windows: Download the pre-compiled Redis [here](https://github.com/dmajkic/redis/downloads)
* Git installed
* Node installed
* No other apps are using ports 3000 or 5000 (The react UI launches on http://localhost:3000 and server on http://localhost:5000)

## Step 1 - Clone the project
```git clone https://github.com/balwillSFDC/SubFinder```

## Step 2 - Define environment variables
Once the project is cloned successfully create a ```.env``` file in the root of the project folder and create/define the following variables:
```
REACT_APP_SFMC_CLIENTID=              // Populate with client Id
REACT_APP_SFMC_CLIENTSECRET=          // Populate with client secret
REACT_APP_SFMC_ORIGIN=                // Populate with Rest URI
REACT_APP_SFMC_AUTHORIGIN=            // Populate with Auth URI
REACT_APP_SFMC_SOAPORIGIN=            // Populate with Soap URI
```

## Step 3 - Start the project locally
To start the project locally, there are 3 locations where you'll either need to run a ```node``` or ```npm start``` command:
```cli
cd path/to/SubFinder
node Server (or simply "nodemon" if you have nodemon installed)
node worker.js
cd react-ui 
npm start
```

## Step 4 - Start the Redis server 
If you haven't already, start the Redis server. You'll know the Redis server is started if you're able to access it from the terminal: 
```
redis-cli     // This should not throw an error and return 127.0.0.1:6379>
ping          // Entering 'ping' should return 'PONG'
```