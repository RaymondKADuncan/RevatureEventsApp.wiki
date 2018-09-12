# Revature Events Application Wiki

The Revature Events App is a new way to gather and organize as a Revature employee. It enables the employees of Revature to create, view, and attend events and get to know eachother in a more casual setting than the day to day workplace. Connect with your fellow Revaturites and build a community.

Welcome to the wiki for our application. This wiki provides ample resources on understanding our application's architecture, implementation, and how to interact with it.

## Viewing and Navigating Application

Access our application through Github Pages link: TOBEDETERMINED

### Create New Account/Log-In

PLACEHOLDER: Creating an account is extremely simple. Once you login there is a log-in menu on upper right corner of screen, enter in same credentials you entered during account creation.

### View Events

PLACEHOLDER: Upcoming and featured events can be viewed on front page. Maybe future options will allow you to choose order of events. Can hopefully eventually search for desired event.

### Create/Delete/Update Event

PLACEHOLDER: Creating, deleting, and updating events can be done in event management view. To access this view do whatever you will have to do once implemented.

### Sign-Up for Event

PLACEHOLDER: To sign-up for an event, click on desired event or perhaps there will be a sign-up button next to event. Can maybe subscribe to recurring events if eventually implemented.

### MORE TO BE ADDED ONCE WE DECIDE WHAT FINAL FUNCTIONALITIES WILL BE

## Services Structure
Our application consists of many services and frameworks in order to create a complete full stack web application.
Here is a full detailed list of these services:

* **AWS RDS Instance**:
We utilized Amazons Relational Database Service to host our data tables and entities used throughout our application. This is where user and event information is stored and accessed.

* **AWS S3 Bucket**:
Amazon's S3 Bucket is what we plan to use for user-uploaded photos, along with photos used throughout our web application. It provides an easy way to access and store photos.

* **AWS EC2 Instance**:
Our Amazon EC2 instance consists of our pipeline which is the backbone of our application. Our instance is running Linux which contains all of our drivers needed to run and host the application. This instance allows us to truly collaborate online by running and hosting our most current builds through Jenkins and Tomcat.

  * **Tomcat**: 
   Server used to host our pipeline through Jenkins.

  * **Jenkins**: 
   Jenkins allows us to create and manage our pipeline and integrate it through Github and Slack. It contains our Maven Project workspace uploaded onto Github and builds it. 

* **Maven**: 
Our Maven project is the Java based back-end implementation utilizing the Spring framework.

* **Spring**: 
The Spring framework, allows us to use the Spring-Data component for Hibernate OJDBC abstraction through Object Relational Mapping. We also use the Spring-MVC component for integration with our front-end utilizing HTTP requests.

* **Angular**: 
Angular is used to manage and implement our front-end through HTML, CSS, and TypeScript. Our Angular front-end connects to our back-end Maven project Pipeline through the EC2 instance hosted on Tomcat. 

* **Github Pages**: 
Github Pages allows us to host our Angular front-end, allowing users to view and interact with our application. 

## Back-End Implementation

Our back-end consists of the remote relational database which is hosted through AWS RDS. This RDS is accessed through Spring Data which allows us to interact with the RDS through Java code. Spring Data then interacts with Spring MVC in order to provide methods accessing our data through HTTP requests which will then communicate with the Angular front-end.

### Relational Database

Our Relation Database consists of two main tables: User and Event. 

The Event table contains all information pertaining to events, these values are:
  * id: Unique Identifier for event
  * name: Name of event given by user that created it.
  * description: Small description of event given by creator.
  * visible: Determines if event is visible for certain users.
  * notification: Determines whether user should be notified of event details.
  * location: Location of event.
  * users: Current list of users attending event.
  * tags: Tags given to the event by event creator.
  * groups: Which groups event is visible to.
  * time: Time of event.

The User table contains information pertaining to the user, these values are:
  * id: Unique Identifier for a user.
  * username: Contains username of user
  * password: Contains password for user
  * role: Determines whether user is moderator or not.
  * events: List of events user is currently subscribed to.
  * groups: What groups user is a part of.

Here is a picture of our ERD showing the relationships of these tables and entities:
![ERD](https://s22.postimg.cc/t1ufu5bwh/Project_2_ERD.png)

### Spring Data Implementation:
  * **POJO Bean Entity Data**:
  * **Repository Layer**:
  * **Service Layer**:

### Spring MVC Implementation:
  * **Controller Layer**:

## Front-End Implementation
Our front end consists predominantly of Angular 6 which we use for the page routing, front end logic, and displaying information. Within Angular, we use:
  * Services to control data flow to and from the from the back end. All HTTP requests are made in the service layer
  * Components to modularize our web site's visual components
  * App routing to display our page's current view, as per the one-page application methodology of Angular