# **PROJECT INCREMENT 3**

## **SMART POLICE**

### **TEAM 14**

1.PRANITHA SAROJ KARUMANCHI

2.GULNOZA KHAKIMOVA

3.SUSHMASRI SURAPANENI

4.SAI KALYAN VYTLA

### **INTRODUCTION**

In these days the car was stolen, cars been crashed are the common problems everyone is facing. So, our application helps the people in finding the stolen cars and it also helps in finding the crashed cars. Which makes work easy for the public and police.

### **PROJECT GOALS AND OBJECTIVES**

**OVERALL GOAL**
The overall goal of this application is to find the stolen car or crashed car and then getting the location of the car. Once after getting the location, it will be sent to the user as a message. For doing all this we use different APIs to get real-time data.

### **SPECIFIC OBJECTIVES**

The main objectives of this application are to find whether the car is stolen or not and also is it crashed or not. It also obtains the location of the stolen car and then sends the message to the user about that particular car. A user can also enter the details of the car like it is stolen or crashed. So, that one can add information and can also get the information about the car by searching the license plate.

### **SPECIFIC FEATURES**

The important features like using the camera to click the license plate and find it whether it is stolen or crashed. The location update is also one of the key features, in this application we get the location of the stolen car and is updated to the user.

### **3.PROJECT PLAN**


### **ZENHUB**

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/doc%20inc%202/issue3.JPG)

In zenhub, we created issues related to increment 3. The main issue is updating  UI, Finding user location and also using clarify API to record moving car and get information. Creating a database both in mobile and web application. All these issues are created in the zenhub.


### **STORIES**

* User will login to the application.
* On begin user use the camera to take a picture
* Using clarify user get the result 
* If the result shows that car is stolen then it sends the message to an owner
* Owner gets the car location.
* If the result shows car is not stolen user goes back to home.

### **PROJECT  TIMELINE, MEMBERS AND TASK RESPONSIBILITY**

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/doc%20inc%202/issue.JPG)

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/doc%20inc%202/issue2.JPG)

We divided the work based on the issues we created. Below are the screenshots regarding the issues we created and the work completed in developing this application.


### **TASK RESPONSIBILITY**

PRANITHA- Worked on location and mongodb. 

GULNOZA- Implemented Authentication using Firebase and Facebook, implemented OpenAL API to get information by license plate, created and deployed endpoints to Heroku using Node.js, implemented connection to MongoDB to get information about vehicle, implemented message sending to user phone using Twilio, implemented Face Verification using Microsoft Cognitive Service Face API 

SUSHMA- Worked on location part and text to speech application.

KALYAN- Mobile app UI and integration of pages

### **BURNDOWN CHART**

We created the milestones and the work we down in progressive time is shown in this burndown chart. We reached all the milestone in time by completing all the issues.

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/doc%20inc%202/burndown.JPG)


### **4.THIRD INCREMENT REPORT**

### **EXISTING SERVICES/REST API'S USED**
* For this project we have used OpenAL API to get license plate.
* Using Heroku we have deployed endpoints.
* Mongodb : store data and handling data related operations(update,delete,add)
* To enter text we have created server.
* Face verification is used to check if the owner is present in the car or not.
* Our application has two modes online and offline.
* Online while driving and scanning license plates.
* Offline to check if the owner is present or not.
* For face detection, we are using Azure Cognitive Services
* Face API - which is machine learning API - using two endpoints Detect and Verify
* Twilio - cloud communication platform used for sending text message regarding the location of stolen car.

### **DETAIL DESIGN OF FEATURES**

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/99.jpg)



![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/10.jpg)



![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/11.jpg)


### **CLASS DIAGRAM**

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/12.jpg)


### **USE CASE**

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/13.jpg)


### **SEQUENCE**

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/14.jpg)


### **ARCHITECTURE**

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/15.jpg)

### **UNIT TESTING**

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/unit.JPG)


![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/documentation%20proj%20increment%202/UNIT%201.JPG)


**IMPLEMENTATION AND DEPLOYMENT**

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/doc%203/Screenshot_20181130-231200_Lab3.jpg)

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/doc%203/Screenshot_20181130-231207_Lab3.jpg)

![]( https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/doc%203/Screenshot_20181130-231537_Lab3.jpg)

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/doc%203/Screenshot_20181130-231611_Camera.jpg)

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/doc%203/Screenshot_20181130-231616_Lab3.jpg)

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/doc%203/Screenshot_20181130-231634_Lab3.jpg)

![]( https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/doc%203/Screenshot_20181130-231801_Camera.jpg)

![]( https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/doc%203/Screenshot_20181130-231809_Lab3.jpg)

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/doc%203/Screenshot_20181130-231926_Camera.jpg)

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/doc%203/temp.JPG)

![](https://github.com/Gnkhakimova/CS5551-Project/blob/master/Documentation/doc%203/IMG_0960.PNG)


### **PROJECT MANAGEMENT**

 **WORK COMPLETED**
* Used OpenAL API to get license plate.
* Mongodb : store data and handling data related operations.
* Face verification is used to check if the owner is present in the car or not.
* For face detection, we are using Azure Cognitive Services


### **RESPONSIBILITIES AND TIME TAKEN**
* End point creation and deployment to heroku: Gulnoza 2hr
* Mlab,Mongo: Pranitha 1:30hr
* OpenAL API, Face API,Twilio : Gulnoza 1hr
* Design Elements:Pranitha,kalyan,Gulnoza 3hr 
* UML Diagram Creation: Pranitha 2hr
* WireFrames: Sushma 1:30hr
* Integrating Pages: Kalyan 2hr
* Location application : sushma,pranitha 2hr
* User Stories: sushma 1:30hr
* Unit Test cases: Kalyan 2hr
* Project Increment Report: Pranitha 1/2 hr, Gulnoza 1/2 hr, Sushma 1/2 hr, Kalyan 1/2hr

### **CONTRIBUTORS**

PRANITHA-25%

GULNOZA-25%

SUSHMA-25%

KALYAN-25%


**[YOUTUBE LINK](https://www.youtube.com/watch?v=jqCkIj6MreA&feature=youtu.be)**





