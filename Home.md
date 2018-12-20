
# Overview of the Houtan Android project

## Goals of the Project / experience / implementation
* Be able to collect the nearby wiFi data with an Android phone.
* Notify the user if the desired location has been reached.

## Experience of the client
### The app's flow of Collecting data 
* The user can choose a "collect" section in the app and create a file with a name of a current location. 
* Button "Collect the data" is pressed which will start recording the wiFi data to the file that was created.
* If no new wiFi details are added to the file for more than 15 seconds, app will stop storing the data and notify the user that the collection is done.

### Notification for approaching the location
* The client has a search bar to type in the destination.
* If the user is close to the desired location, phone will vibrate and give a notification.

## Implementation of the project
### Data collection
* Create a new "Collect data" section where the surrounding wiFi data is being constantly updated.
* In that section, app will have an EditText where the location name/file is typed and a Button below it, that starts recording the data.
* When the data is being stored to the .csv file, a progress bar is present.
* We implement an algorithm that checks if the same records are not being stored.
* Every 15 seconds the app reads the file and checks if any new data was recorded. If not, the data collection process is done and we come back to the main page with a notification which says that data has been successfully recorded.

### Notification about approaching the destination
* Make a search bar where the user types in the destination. The search bar gives hints of the locations that we have stored.
* The app constantly (every 3-5 seconds) scans the nearby wiFi data and checks if there is a match with the location data that we have.
* To confirm the location, the detected data and stored data should have a signal strength and MAC address match of at least three wifi signal records.
* If it matches, the phone will vibrate and give a notification that the destination has been arrived.






