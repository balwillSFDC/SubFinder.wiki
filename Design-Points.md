SubFinder uses a combination of two NPM projects; a React Frontend (built using create-react-app) and Node backend (express server for API, proxy, & routing). That is why there are 2 ```package.json``` files. There is also the ```Worker.js```, which manages the Redis queue. More on the file structure and purposes below; 

* ### ```react-ui```
  * ```components``` - Contains all the react components used by the app. React components use class component format
  * ```stateManagement``` - Contains all the logic for managing the App's state using Redux + Redux Thunk
* ### ```server``` - Uses express to manage the App's server endpoints 
* ```App.json``` - Used to configure settings for the "Deploy to Heroku" button
* ```sfmcHelper.js``` - Contains all the main backend functions that retrieve data from SFMC using the [SFMC Node SDK](https://github.com/salesforce-marketingcloud/FuelSDK-Node) 
* ```worker.js``` - Manages the Redis queue using [bull queue manager](https://github.com/OptimalBits/bull). When a "FIND_SUBSCRIBER" job is added to the queue, the worker.js file will execute the ```findSubscriber()``` function