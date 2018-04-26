# Design Document 

## System Requirements 

### Operating System 

* Windows OS, any model higher than XP 
* Mac OS 
* Linux 

### Ionic 

A fresh Install of Ionic should be done if it has not already. Download Ionic with an NPM CMD install by using
 > npm install -g ionic@latest

 to get the latest version of Ionic framework. To test and if you have Ionic installed and the version you can use 

> ionic -v 

your version number will be returned to you if installation was successful 

### Angular 

Installation of angular is just as simple as ionic and can also be done via the CMD.

> npm install -g @angular/cli 

Angular is a platform that makes it easy to build applications with the web. Angular combines declarative templates, dependency injection, end to end tooling, and integrated best practices to solve development challenges. The main use of angular for our project was for our Firebase database which took user details for login. 

## Design Process

The process for the app was a long one, it took a bit more time than originally anticipated so by the end of it we were not able to implement the battery function for users in chat rooms. The design process is labelled below in weekly stages 

### Week 1  

For our first week of the project we discussed various different app ideas as well as what languages we were to use. Awful lot of talk on what possible technologies we could use as well since we have been given free reign to create what ever we like. After much discussion we have narrowed down our app choices to an assignment tracker and the before mentioned chat app. 

### Week 2

Week two was mostly used to look over research on the various different languages we could code the app in as well as different types of technology we could use to help actually make our app. After some heated debates and much discussion we decided to use Ionic version 3 as it was new at the time and we heard many good things about it. 

### Week 3

We decided on the project for definite at this stage, a chat app which would try and use the users battery life as a "variable". With everything decided on we went to work on the app by installing ionic and all the other technologies used. Week 4 is when the code started. 

### Week 4 

This is the week when the main coding was started. We discussed plans about incorporating a database for user login and after research we decided to use Firebase. By the end of the week we had a login page that allowed users to enter in there email and choose a password which would be shared to Firebase, the user would then use those credentials to login to the app.

### Week 5 

This week we added the ability for the user to recover there passwords with firebase. By clicking on the recover option they would be prompted to enter the email they used for there account and a password recovery email would be sent to them. Everything went fine. 

### Week 6

For week 6 we decided to actually start on getting the messenger function of the app working. This week was mostly dedicated to research of solutions on how to obtain this. We added a chat room page to our Ionic app for testing purposes. 

### Week 7 

After playing around with messenger code for awhile we had it "kinda" working. Messages would send to the chat room but it didn't exactly look pretty. User sign in and log off notifications were  filling the chat feed even though sometimes they shouldn't of been in there. As well as that, we also had the problem that all users chat messages would appear on the same side of the page which made it a bit harder to keep track of who was talking. 

### Week 8 

Added Android packages for testing purposes. Once they were added to the app we were able to actually test and see what it looks like on an actual android phone (IOS was not added as neither of us had IOS compatible devices.

### Week 9 

We were able to fix our chat app. We temporaily removed the user login notifications for the chat room as well as the time stamps and then fixed the output of messages so its easier to keep track of them 

### Week 10 

Re added in time stamps and user login notifications. We also added the ability for the user to select different rooms they can enter that represent different conversation topics. We unfortunately did not have the time to implement the user battery function like originally planed. 

## Recommendations For Future Development

* Try and implement the battery feature that was originally planned 
* Add encryption for user names and passwords 




