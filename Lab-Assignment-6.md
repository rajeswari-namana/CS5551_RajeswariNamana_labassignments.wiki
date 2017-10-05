# ASE Lab Assignment 6:
**<div>Name: Rajeswari Devi Namana</div>**
<br>
**<div>Class Id: 29</div>**

***


## Task 1:
To create an ionic application with a Home page having Mashup of at least Two Web Services. One of them should be from the list of knowledge services and they should be different from the two services you used in your Lab 3 assignment. Application should have good UI/UX.
<div>

***

## Application screenshots and description:
***
### Login Page:
After login the user will be navigated to Movies Page.

### Register Page:
New users can register by clicking the bottom of Login Page.


### Movies Page:
I have used the "TMDB" api to display the list of currently playing movies in theatres.
In this page the movie name, their poster and popularity are displayed. The images in this page are clickable. 

### Popularity Analysis Page:
Once the image is clicked its Popularity Analysis is displayed as positive or negative by analyzing the popularity value of the movie. For this analysis I have used "uclassify" api and trained the data by providing popularity below 50 as complete negative and above 80 as complete positive and in between values as 50 percent as positive and 50 percent as negative.

## Task 2:
Write at least 3 unit test cases related to your application.
<div>

***
### Karma screenshots:
I have generated karma config file.

### Test cases:
I have run tests for the following test cases:
1. I have created my application in ionic2 , so i have used angular2. The first test case was run for every '@component' should consist of a selector specified.
2. The registration fields should not be left empty by the new user while registering.
3. I have registered for one user by my name.So, the username for already registered user should match Rajeswari.

 
