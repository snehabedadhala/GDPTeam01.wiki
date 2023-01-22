
# Table Of Contents
[1. Introduction](#1-Introduction) <br>

[2. Project Scope](#2-Project-Scope) <br>

[3. Project Objective](#3-Project-Objective) <br>

[4. Project Structure and Flow](#4-Project-Structure-and-Flow) <br>
 * [Phase I](#Phase-I)
 * [Phase II](#Phase-II)

[5. Design Architecture](#5-Design-Architecture)<br>

[6. Team Notes](#6-Team-Notes)<br>
* [08/24/2022](#08242022) <br>
* [08/26/2022](#08262022) <br>
* [08/31/2022](#08312022)<br>
* [09/7/2022](#09072022)<br>
* [09/16/2022](#09162022)<br>
* [09/23/2022](#09232022)<br>
* [10/10/2022](#10102022)<br>
* [10/24/2022](#10242022)<br>
* [10/31/2022](#10312022)<br>
* [11/14/2022](#11142022)<br>
* [01/22/2023](#01222023)<br>


[7. Tech Stack](#7-Tech-Stack)





***

### 1. Introduction

Bearcat Commute is a web application where students sponsor or request a ride through the app. Both driver and rider register to the application. Once they login, they will select their roles and update all their details to start the ride. If selected as rider, Request Ride UI is displayed
List of available rides are displayed. Rider can select the appropriate one. Rider can submit a request by clicking 'Request Ride' button.
If selected as driver, Driver can enter the details of his route and submit the ride offer. Driver will receive an alert when rider submits a request.
Driver can either accept or reject the request. If driver accepts the request, alert is sent out to rider. If driver rejects the request, alert is sent out to rider. Driver and Rider meets the next morning at pick up spot and drives to work/school.<br>
We have implemented MVC .NET core in GDP2 which was previously ASP.NET architecture in GDP1. We have added views, models, and controllers to the project in visual studio and migrated completely.

***
### 2. Project Scope 
The scope of the project is works specific for the university town premises to help the students to have planned and safe commute. 

***
### 3. Project Objective
The objective of the project is to present a web based application which provides a communication platform between driver and rider. Car driver will be able to post a notice announcing that (s)he has been traveling between some particular locations to search a travel-mate which would help the passengers to get ride in hard time.

***

### 4. Project Structure and Flow
#### Phase I<br>
[Project Workflow](https://github.com/snehabedadhala/GDPTeam01/files/9536294/Project.Workflow.pdf)

#### Phase I<br>
[Project Workflow.pdf](https://github.com/snehabedadhala/GDPTeam01/files/9630226/Project.Workflow.2.pdf)

***
### 5. Design Architecture <br>
Prototype of Database Schema <br>
[ERDiagram](https://user-images.githubusercontent.com/98125585/189374933-a0e043fc-af23-4bba-8636-6fbfc6da8b43.jpeg)

Prototype of UI/UX Design:<br>
[Project Workflow](https://github.com/snehabedadhala/GDPTeam01/files/9536294/Project.Workflow.pdf)

***
### 6. Team Notes<br>

#### 08/24/2022<br>

All the team members have participated in zoom meeting with professor. We have shared couple of ideas like find your space (parking lot tracker app) and about the dining app for the northwest Missouri state university.
We have explained the technologies used in the project like CSS, HTML, JavaScript. Our ideas are looking for like minimum viable products. Professor has suggested some deep insights to make the projects real time by helping with idea of shoot with camera in parking slot for find your space app and to get a dynamic menu data from the Dining app.
Conclusion: As per the professor feedback we are looking forward to check with concern departments to get the data to make the project real time. Apart from this, we informed professor, we will look for more feasible ideas.

### 08/26/2022 <br>
Informed professor about the challenges with UPD approval.
Proposed a new idea called “Bearcat Commute”. The goal of this project Goal is to develop a web application where riders and driver’s profile will have logins. If selected as rider, request Ride UI is displayed Input form is provider to collect the from and to address of rider and time of the ride. Rider can submit a request. If selected as driver, driver can enter the details of his route and request for any available riders in the same route, driver submits the request. Algorithm runs every day in the evening from 7 to 9 PM to match drivers and riders. Sends notification with the ride details including timings. Driver and Rider meet the next morning at pick up spot and drives to work/school.
Explain how our app overcoming the tap ride cons. Explained app is specific to university. Professor has given approval for web application and IOS.


### 08/31/2022<br>
Presented prototype of our web application “Bearcat Commute”. Explained all the components of the application which has login page where riders and driver’s profile will have logins. If selected as rider, request ride UI is displayed. List of available rides are displayed. Rider can select the appropriate one. Rider can submit a request by clicking 'Request Ride' button.
If selected as driver, Driver can enter the details of his route and submit the ride offer. Driver will receive an alert when rider submits a request. Driver can either accept or reject the request. If driver accepts/rejects the request, alert is sent out to rider. 
Professor suggested to prepare ER diagrams and database schema for the application.

### 09/7/2022<br>
In meeting, we explained the data base schema with all entities, professor asked to come up with relationships between the entities and prototype. Also guided us to maintain the project stack in the Microsoft Visio and instructed to get the licensed software from the concerned department. Also, we proposed that we are aiming to research on integrating the google maps with web application
We replied that will come up with relationship in the database schema, ensure that we will work on API’s and libraries that support the google maps with web application. Also, we had a meeting with the Personnel in the IT department regarding the Microsoft Visio. They said that they will get back to us. Looking forward for their response.

### 09/16/2022<br>

Professor asked about the updates in the ER schema. And we completed the Data Schema with relationships. Presented our login page which we developed using html, CSS and java script. Professor insisted us to make the UI page functional. He informed to us to develop a connection between driver and rider pages. Presented our GitHub repositories with README, project, and updated wiki in it. Professor asked few modifications in them and we updated accordingly. Asked us to name the google maps reference links with proper name.
Action items: 
1.	Login page functionality.
2.	Connection between rider and driver pages i.e., communication between driver and rider.
3.	Update the wiki page.

### 09/23/2022<br>
Developed Driver registration page and records are being created in the database. Professor suggested action item: how rider and driver communicating? Explained we have a clear picture on this and will work on once the registration pages are done. Professor suggested to create a dummy account and dummy records and request the rides. Asked to create fake records and focus on communication. Explained we need to create the rider registration page and work later on creating the communication. Explained that we need to write the code for the clear function. Presented connection from database to the driver connection page. SID is roadblock. Explained connection made between the front end and back end.

Action item 1: Develop Driver broadcast page (future rides schedule at what time available)
Action item 2: Develop Rider broadcast page (how passenger reaches the driver and rider should know who is available on future ride time. Send a request to driver).
Action item 3: Back4app for centralized database and can be used for testing database.
Action item 4: Need table of contents on wiki and project

### 10/10/2022<br>
Developed Driver entry page and schedule page for driver. The driver entry page must be registered by the driver by filling in all the fields like the number of seats available, and route details. All the registered rides are displayed on the scheduled pages in a grid format. We have an issue populating data in the schedule page grid. Professor asked to resolve the issue of displaying the details of the ride.
Professor asked to work on the next action items 
•	Fixing the Scheduled rides pages by displaying the driver rides
•	Work on Rider Broadcast features 
•	Research on Back4app to implement it

### 10/24/2022<br>
Professor advised us to check for azure and google cloud for a centralized database, and check for Heroku. The team replied that once after developing the app, will look to buy a server. We explained that we are using a licensed version might be a problem further. The professor asked to check subscription hosting. We need to check to upgrade the .net framework from version 3.5. Asked to check the solution to change the framework version. We explained the UI validation on the ride page about the seat’s availability. The driver is having a screen where the no. of rides booked where can accept and decline.
Next action items:
 1) Need an update on the centralized database.
2) Need to see more screens.
3) Work on UI validations.

### 10/31/2022<br>

Professor advised us to check for azure and google cloud for a centralized database, and check for Heroku. The team replied that once after developing the app, will look to buy a server. We explained that we are using a licensed version might be a problem further. The professor asked to check subscription hosting. We need to check to upgrade the .net framework from version 3.5. Asked to check the solution to change the framework version. We explained the UI validation on the ride page about the seat’s availability. The driver is having a screen where the no. of rides booked where can accept and decline.
Next action items:
 1) Need an update on the centralized database.
2) Need to see more screens.
3) Work on UI validations.

### 11/14/2022<br>

Once the driver rejected the ride, it's not reflected on the rider’s end. create the validations on every screen. Need to create the sessions to track the user login details.
After the workshop, we work on data changes when we click on the pop-up. Able to store, before there was an issue. Update about the action items. Discussion about the action items. We explained we need to research MySQL to connect the project with RDS by free tier. Explained that we need to check with a subscription. What are the tasks we work on:
1)	Menu modules: For each screen need to maintain an ID
2)	Write code on the MySQL server.
3)	screens for tracking the rejected ride. The rider going to have more two screens what are the rides he booked and went through it


### 01/22/2023<br>
We are working on migrating from asp.net to core.net. Apart from migration we are working on validating email addresses, sending email notifications, and integrating google maps. implementing the report screen of rider and driver for a month. From last what is progress? we have migrated the login page. How many new screens? 3 to 4 screens. What  is the cloud service? previously we used was, after migration, we will integrate MySQL as database.

***

### 7. Tech Stack <br>
**Front End:** HTML, CSS, Java Script<br>
**Back END:** C#<br>
**Database:** Microsoft SQL<br>















