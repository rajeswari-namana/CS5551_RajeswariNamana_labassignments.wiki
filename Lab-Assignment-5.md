# ASE Lab Assignment 5:
**<div>Name: Rajeswari Devi Namana</div>**
<br>
**<div>Class Id: 29</div>**

***


## Task:
To create a creative Android application for detecting captured images - (a) Image should be populated by using Camera or Gallery. (b) Identify the captured image using clarifai API, use : https://clarifai.com/modelsc. Use the identified object to find it at your nearest shopping location, use : https://bestbuyapis.github.io/api-documentation/?javascript#complex-searches. Hint for the gallery feature and item finder would be Intent.ACTION_GET_CONTENT 
or Intent.ACTION_PICK
<div>

***

## Application screenshots and description:
***
### Home Page:
The home page, of the application provides options to choose to take picture, predict image from gallery and to find a store where the predicted product will be available. 

![](https://raw.githubusercontent.com/rajeswari-namana/CS5551_RajeswariNamana_labassignments/master/Lab5/Documentation/1-.PNG)

### Gallery Pages:
Since I don't have an android device I used pictures present in gallery of android emulator to make a prediction. 


![](https://raw.githubusercontent.com/rajeswari-namana/CS5551_RajeswariNamana_labassignments/master/Lab5/Documentation/2-.PNG)


![](https://raw.githubusercontent.com/rajeswari-namana/CS5551_RajeswariNamana_labassignments/master/Lab5/Documentation/3-.PNG)

### Prediction Pages:
Clarifai API is used to predict the images.
First prediction is for a picture of waterfalls.

![](https://raw.githubusercontent.com/rajeswari-namana/CS5551_RajeswariNamana_labassignments/master/Lab5/Documentation/4-.PNG)

Second prediction is a for a picture of a laptop.

![](https://raw.githubusercontent.com/rajeswari-namana/CS5551_RajeswariNamana_labassignments/master/Lab5/Documentation/5-.PNG)

### Store Location Page:

Best Buy API has been used to find the nearest stores.

![](https://raw.githubusercontent.com/rajeswari-namana/CS5551_RajeswariNamana_labassignments/master/Lab5/Documentation/6-.PNG)


## Link to source code:
[DetectPicApp - Source Code](https://github.com/rajeswari-namana/CS5551_RajeswariNamana_labassignments/tree/master/Lab5/Source)