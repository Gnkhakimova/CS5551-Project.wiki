# **ADVANCED SOFTWARE ENGINEERING**
## **PROJECT INCREMENT 2**
## **SMART POLICE**

### TEAM 14
1.Pranitha Saroj Karumanchi(24)

2.Gulnoza Khakimova(28)

3.Sushmasri Surapaneni(48)

4.Sai Kalyan Vytla(56)

## **1.INTRODUCTION**
In our day to day life, safety places a major role. Car accidents, our cars been stolen these are some of the common issues nowadays. So, this application mainly focuses on the detection of the vehicle whether it is stolen or not by the license plate.

## **2.PROJECT GOALS AND OBJECTIVES**

### OVERALL GOAL:
The main goal of this application is to provide a secure and easy way to find the stolen cars using the license plate.
In this application where scanning the license plate and getting the information is the major part. For this, we call different APIs to get the information.

### SPECIFIC OBJECTIVES:
The objective of this application is to find whether the car is stolen or whether it has any reports like crash activity happened in the past. In this application, we have a camera from which wi get the input and check the image data with the database and get the result of that particular car. Therefore it would be easy to find the stolen car in a very efficient manner.

### SPECIFIC FEATURES:
Using the camera we can upload the image and find the data easily
We can also go through the records round the clock anytime anywhere
We can easily identify the car if it was stolen or crashed 
We can notify the police by updating the data by giving car license number and whether it is crashed or stolen.

### SIGNIFICANCE:
As there is too many application which provides you the information about the car whereas our application seemed to be different as it is mobile friendly and easy to access and get the information on a single click. Our application is also seemed to be worth of time as it processes the information and produces data about the car as it is stolen or crashed in minutes so, it would be easy to report to police.

## **3.PROJECT PLAN**

### ZEN-HUB SCREENSHOT
In the second increment, we have different issues related to social media login, license plate reader, getting details of the car. Which includes API for reading the license plate and another API to make calls to the database and get the result.

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/doc%20inc%202/issue3.JPG)


### STORIES
* As a user, we want to login to the page
* We need to take a picture of the license plate
* It displays the result of the license plate
* The user needs to enter license plate details if needed to know whether it is stolen or  not
* Now the search is done by license number and displays the result by retrieving data from the database

### PROJECT TIMELINE, MEMBERS AND TASK RESPONSIBILITY
We have created the issues according to the work. The below screenshots are the issues in their respective categorization based on the completion of the work.

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/doc%20inc%202/issue.JPG)


![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/doc%20inc%202/issue2.JPG)

### TASK RESPONSIBILITIES
PRANITHA-Mongo, Mlab, UML diagrams.

GULNOZA-Server, endpoints creation and deployment to Heroku, Firebase integration for registration page, Clarifai API, Node.js which connect to Mongo DB to perform search and add to database. 

SUSHMA-Integration of pages, Wireframes

KALYAN-UI, Test cases, User stories

### BURN-DOWN CHART
We have created the burndown chart for the issues we created and we also attached milestones for that. Below are the respective screenshots for the burndown chart.

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/doc%20inc%202/burndown.JPG)

## **4.SECOND INCREMENT REPORT**

### EXISTING SERVICES/REST API's USED

**FACEBOOK API**: We gave Facebook as an O Auth login to the users for login into the application. It is the easy way to login for many of the users as it is one of the common social media.  

**OpenALPR**: This API is used in the application to get the details of the car by taking the picture of the license plate, it returns Plate number, Model, Year, State and color of the vehicle.

**HEROKU**: It is a pass, it allows us to deploy our application and make calls to get the information available to our application. We create a server using Node.js and added two endpoints for adding and searching license plate. Added MongoDB dependencies to it so our server will have access to our database. We are passing plate number to GET request and getting information if the car is stolen or if it was involved in the car accident. Also, we can add plate number into our database. Since we could not find any open and free APIs to get information about the vehicle we created our own server with example data-sets.        
 
**Clarifai API**: We are using Clarifai to predict image by passing image URL. We are using the General model to perform image recognition and displaying the first three results. We tried to perform person could but is not available withing Clarifai yet. 

## **DETAIL DESIGN OF FEATURES**

### WIREFRAMES


![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/99.jpg)



![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/10.jpg)



![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/11.jpg)



### CLASS DIAGRAM

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/12.jpg)


### USE CASE

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/13.jpg)

### SEQUENCE

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/14.jpg)

### ARCHITECTURE

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/15.jpg)

### USER STORIES
* As a user I want to login to the application so that I can access the application.
* As a user I want to use the camera so that I can click the picture.
* As a user, I want to take a picture of the license plate so that it is verified.
* As a user I want to check the result of the car so that I can notify to police as it is stolen.
## **TESTING**
### UNIT TESTING

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/unit.JPG)


![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/UNIT%201.JPG)

## **IMPLEMENTATION AND DEPLOYMENT**

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/16.jpg)


![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/17.jpg)


![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/18.jpg)


![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/19.jpg)



![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/21.jpg)




![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/8.jpg)


![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/5.jpg)


![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/4.jpg)


![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/3.jpg)


![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/2.jpg)


![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/1.jpg)


![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/doc%20inc%202/IMG_1347.JPG?raw=true)


![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/doc%20inc%202/D28DBBDD-932A-4186-B089-B57BD8A233F7.jpg?raw=true)





## **PROJECT MANAGEMENT**


### Work Completed
The tasks we completed in this increment
* Clarifai API used for getting information about image with passengers in the car.
* Mlab, Mongo DB and Firebase DB are used to store the database.
* Heroku to deploy our application and get access by making calls.

### RESPONSIBILITY  AND TIME TAKEN
* End point creation and deployment to heroku: Gulnoza 2hr
* Mlab,Mongo: Pranitha 1:30hr
* Clarifai API, Node.js connection: Gulnoza 1hr
* Design Elements:Pranitha,kalyan,Gulnoza 3hr 
* UML Diagram Creation:Pranitha 2hr
* WireFrames: Sushma 1:30hr
* Integrating Pages: Sushma 2hr
* User Stories: Kalyan 1:30hr
* Unit Test cases: Kalyan 2hr
* Project Increment Report: Pranitha 1/2 hr, Gulnoza 1/2 hr, Sushma 1/2 hr, Kalyan 1/2hr
### CONTRIBUTORS
PRANITHA-25%

GULNOZA-25%

SUSHMA-25%

KALYAN-25%


## **WORK NEED TO BE COMPLETED**


![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/Capture.JPG)









