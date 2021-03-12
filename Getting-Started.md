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
_NOTE: It's recommended to right click the button and select "open in new tab" so you can continue following along on this page_ <br>
[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy)
* Define your App name (this can be anything since the name only displays in Heroku)
* Define the Config Vars based on the Installed Package you created in Step 1
* Click "Deploy App" button. _NOTE: this can take ~5 minutes_
* Navigate to the App after it successfully deploys and open the Resources tab. Ensure the Worker Dyno is enabled by clicking the Edit icon and turning it one. **IF YOU DON'T COMPLETE THIS STEP THE APP WILL NOT WORK.**
* Go to the Settings tab and copy the Domain URL. You'll need this for Step 3

### Step 3 - Add "Marketing Cloud App" Component to the Installed Package 
* In your Installed Package in SFMC, click "Add Component" and select "Marketing Cloud App"
* Define the name as "SubFinder"
* Copy and paste the Heroku Domain URL from step 3 into your Login Endpoint. For Logout Endpoint, simply copy and paste the same url, but add "/logout" at the end of it

### The SubFinder App should be listed under the AppExchange NavBar item now in SFMC!