## Issues 
* When we have started working on GAE datastore, it converted to Firestore database. Which took time to understand. Though it was very easy and convenient to use.
* Then we have faced some issues regarding fething the tweets data from datastore. Because everytime it shows some 500 error code and we need to debug it from GAE. But GAE debugger helps us a lot. We can easily find the debug logs no need to write anything to retrive the logs.

## GAE Datastore
* We are using Firestore databse to store, update, fetch or delete our tweets.
* We have written a java class "DataStoreServlet.java" to do all our tweets related queries.
* We have added the table and it's entities through this class only.

## Screenshots!!

### 1. Screenshot of the GAE Dashboard of the current project (PROJECT 1)

![](https://github.com/mehtanikita/WebSystems_Project1/blob/master/src/main/webapp/Images/GAE1.PNG)

### 2.Screenshot representing the GAE data store and it's entities.

![](https://github.com/mehtanikita/WebSystems_Project1/blob/master/src/main/webapp/Images/GAE2.PNG)
There is one table called "tweet" and with 7 fields which are, first_name, last_name, picture, status, timestamp, user_id, visited_count. Here user_id is for database reference other than that, all the fields are displayed in the application.

### 3.Screenshot representing the code movement to GAE..

![](https://github.com/mehtanikita/WebSystems_Project1/blob/master/src/main/webapp/Images/GAE3.PNG)