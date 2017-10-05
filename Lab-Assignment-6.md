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
This is the start of the application.

![](https://raw.githubusercontent.com/rajeswari-namana/CS5551_RajeswariNamana_labassignments/master/Lab6/Documentation/3.PNG)

![](https://raw.githubusercontent.com/rajeswari-namana/CS5551_RajeswariNamana_labassignments/master/Lab6/Documentation/4.PNG)

### Register Page:
New users can register by clicking the bottom button present in Login Page.

![](https://raw.githubusercontent.com/rajeswari-namana/CS5551_RajeswariNamana_labassignments/master/Lab6/Documentation/5.PNG)

![](https://raw.githubusercontent.com/rajeswari-namana/CS5551_RajeswariNamana_labassignments/master/Lab6/Documentation/6.PNG)

### Movies Page:
After logging in the user will be navigated to MoviesPage. And user can also navigate back by using the "Back" option. I have used the "TMDB" api to display the list of currently playing movies in theatres.
In this page the movie name, their poster and popularity are displayed. The images in this page are clickable. 


![](https://raw.githubusercontent.com/rajeswari-namana/CS5551_RajeswariNamana_labassignments/master/Lab6/Documentation/7.PNG)

User can also get to this page by clicking the bottom nav bar "Movies" option.

![](https://raw.githubusercontent.com/rajeswari-namana/CS5551_RajeswariNamana_labassignments/master/Lab6/Documentation/8.PNG)

The page can be scrolled down to see the complete movies list.

![](https://raw.githubusercontent.com/rajeswari-namana/CS5551_RajeswariNamana_labassignments/master/Lab6/Documentation/9.PNG)



### Popularity Analysis Page:
Once the image is clicked its Popularity Analysis is displayed as positive or negative by analyzing the popularity value of the movie. For this analysis I have used "uclassify" api and trained the data by providing popularity below 50 as complete negative and above 80 as complete positive and in between values as 50 percent as positive and 50 percent as negative.

![](https://raw.githubusercontent.com/rajeswari-namana/CS5551_RajeswariNamana_labassignments/master/Lab6/Documentation/10.PNG)

## Task 2:
Write at least 3 unit test cases related to your application.
<div>

***
### Karma screenshots:
I have generated karma config file.

![](https://raw.githubusercontent.com/rajeswari-namana/CS5551_RajeswariNamana_labassignments/master/Lab6/Documentation/11.PNG)

![](https://raw.githubusercontent.com/rajeswari-namana/CS5551_RajeswariNamana_labassignments/master/Lab6/Documentation/12.PNG)

### Test cases:
I have run tests for the following test cases:
1. I have created my application in ionic2 , so i have used angular2. The first test case was run for every '@component' should consist of a selector specified.
2. The registration fields should not be left empty by the new user while registering.
3. I have registered for one user by my name.So, the username for already registered user should match Rajeswari.

***

## Link to source code:

[https://github.com/rajeswari-namana/CS5551_RajeswariNamana_labassignments/tree/master/Lab6/Source/moviesAround](MoviesAround App)

***
 
