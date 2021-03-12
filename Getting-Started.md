### Prerequisites
* Admin access to SFMC
* Access to Heroku Account

### Step 1 - Create an Installed Package in SFMC
* In SFMC, navigate to Setup > Apps > Installed Package
* Click "New" 
* Enter "SubFinder" for the Name. Description is optional. Click Save
* In your installed package, click "Add Component" button and select "API Integration". Then select "Server-to-Server" integration type. For the Scope, check the following properties;
  * List and Subscribers
    * Read
    * Write
  * Data Extensions
    * Read
    * Write
* Click Save

### Step 2 - Deploy to Heroku 
* For your convenience, you can deploy to Heroku by simply clicking the button below:
[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy)
