## DESCRIPTION 

Creating a Social Network Application on Facebook. This app will feature the non-trivial use of data via the GAE datastore.  Implementing a Twitter application where we  will collect data from the user and store all TweetFriends in the GAE datastore. We should be using data from the datastore as well as collecting new data from the user. Along with tweets you should present the user with their name, user profile image all from Facebook api call. Also,  present them the ability to 1) post the tweet on their facebook page/timeline and 2) send a direct message to friends with the tweet they just made as a content.


###  1. Image of code pushed into the github repository

![](https://github.com/mehtanikita/WebSystems_Project1/blob/master/src/main/webapp/Images/Github%20repo.png) 

### 2. Screenshots showing the history of commits 

![](https://github.com/mehtanikita/WebSystems_Project1/blob/master/src/main/webapp/Images/CommitHistory.PNG)

###  3. List of java or jsp files
**DataStoreServlet.java**
This java file contains all the logic related to GAE datastore. How we are fetching the data from datastore, how we are adding or updating in the datastore.

**GoogleAnalyticsTracking.java**
By name, we can get an idea that this will track the trackingID of the user.

**direct_tweet.jsp**
Whatever we are seeing in the homepage, the logic is written here. We can type a direct tweet and click on submit and it is getting stored in GAE datastore.

**friendsTweets.jsp**
By using this jsp file, we are fetching friends' tweets. If I am using the application then whoever I am friends with, I can see thier tweets.

**getmytweet.jsp**
One button is there "Click here for the Tweets!!", by clicking this button, I am able to see my all past tweets.

**toptweet.jsp**
We are fetching top 10 tweets by ascending order to display top 10 tweets.

**tweet.jsp**
This is the home page of the website, where the dialogue box is there to add the tweets.

**tweet.js**
All the js code which is related to website is here. Plus, the facebook javascripts is also here.

**tweet.css**
We have added all the required css in one css file.


