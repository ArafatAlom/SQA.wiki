# Software Requirement Specification(SRS)

# Contents

### [1 Introduction](#Introduction) 

* 1.1 Purpose
* 1.2 Intended Audience  
* 1.3 Intended Use  
* 1.4 Product Scope
    * 1.4.1 Description  
    * 1.4.2 Purpose  
    * 1.4.3 Objectives 
    * 1.4.4 Business Goal
* 1.5 Risk Definition

### [2 Overall Description](#Overall-Description)
 
* 2.1 User Classes and Characteristics  
* 2.2 User Needs  
* 2.3 Operating Environment
    * 2.4.1 Server Side  
    * 2.4.2 User Side 
* 2.4 Constraints  
    * 2.4.1 Server Constraints  
    * 2.4.2 User Constraints  
* 2.5 Assumptions  

### [3 Requirements](#Requirements)  

* 3.1 Functional Requirements
    * 3.1.1 Functional Requirement of Student/Guardian 
    * 3.1.2 Functional Requirement of Tutor 
* 3.2 Non Functional Requirements
    * 3.2.1 Performance Requirements
    * 3.2.2 Safety Requirements
    * 3.2.3 Security Requirements 
    * 3.2.4 Software Quality Attributes

# Chapter 1

## Introduction

### 1.1 Purpose

The purpose of this Project is to provide an online platform for both teacher guardian so that they can communicate find tutor tuitions here. Its motto is to provide the best tutors to the honorable guardians and deliver the perfect tuitions to the much-needed tutors. It believes in quality rather than quantity. There are various levels tutors are available here. Guardian can find their desired teacher for their child through this.

### 1.2 Intended Audience
Intended audience is defined as the group of people for which a service or product is designed. This project is a prototype for the Tuition Media System.<br>This project is design for:<br>
* **Teacher:** Who is finding tuition.<br>
* **Guardian:** Who is finding tutor for his/her child<br>
* **Student:** Finding for desired teacher
* Developers
* Managers
* Documentation Writers

### 1.3 Intended Use
This project is used for finding tutor as well as tuitions:
* Users must be able to use search engine properly
* Teacher have to update their prole properly
* Student must be given correct requirement information for their desired teacher
* Project managers can change document as per need for this project

### 1.4 Product Scope

**`1.4.1 Description :`**<br>
Tuition media app is for students and teachers. It will be vastly beneficial for both teachers and students. It is a software for getting tuition without any difficulty by making the communication between teachers and students easier.

**`1.4.2 Purpose :`** <br>
It’s purpose is to get tuition for both teachers and students. 

**`1.4.3 Benefits/Objectives :`** <br>
The benefits are –
1.	Good advertisement for teachers.
2.	Proper information will be shown.
3.	No third party interference.
4.	Proper communication between teachers and students.
5.	Students will get better options.

**`1.4.4 Corporate goals :`**<br>
1.	Become the most popular website/app for teachers and students in 5 years.
2.	Gather at least 60 percent of students and teachers in a short time.
3.	Solve unemployment problem and boost the economy.
4.	Become the largest education platform.

### 1.5 Risk Definitions 

   **1. Unnecessarity     :** This software can be totally unnecessary because people may find it easier and more comfortable in the old way.<br>
  **2.	Miscommunication :** Teachers or students can be misguided.<br>
  **3.	Fake Accounts    :** There can be many fake accounts in both cases.<br>
  **4.	Fake Information :** Given information can be false.<br>
  **5.	Fraud            :**  Both teacher or student can fool each other.<br>

# Chapter 2

### 2.1 User Classes and Characteristics

**User Classes :**
1.	Student/Guardian.
2.	Tutor

**User Characteristics :** <br>
The software will have all the necessary functionalities. The user must understand the Basic English and computer relations and able to give required information and make queries. Both teacher and student must provide valid information. 

### 2.2 User Needs

An user will be use this application for finding tutor and tuition. Though this is very easy to use but if any interaction is needed , the user will able to ask or suggest anything throughout the comment section. But to interact the user must be a registered user.

### 2.3 Operating Environment
 **`2.3.1 Server Side `**<br>

* Operating System: Linux/Windows
* Platform: : Java
* Front-End: Html,CSS,JS
* Back-End: Java
* Framework: Java Swing
* Database: SQL+ database <br>

**`2.3.2 User Side`** <br>

* Operating System: Linux/Windows/MacOS/Android
* Browser:<br>
      1. Mozilla Firefox : 54+ <br>
      2. Microsoft Edge: 15+ <br>
      3. Google Chrome: 51+ <br>
      4. Safari: 10+ <br>
      5. Opera: 38+ <br>

### 2.4 Constraints
Constraints are those which must be fullled for the application to run or to be used properly. Our web application has some constraints from both server and user ends. Constraints for our web application is listed below: <br>

**`2.4.1 Server Constraints`** <br>
Server must give access to multiple users at a time to use project app and it must have the capability to take the load. Developers may need to create the whole database system to store and retrieve data when necessary .All server side services must be available over a Restful API. Server must have to provide a beautiful and user friendly user interface to the user for interaction. Proper security system and user data protection facility. No access without proper authentication.

**`2.4.2 Server Constraints`** <br>
User must have a device which can connect to the internet and can run one of the above mentioned browsers.
 
### 2.5 Assumptions
It is assumed that
1.	Every users has a smart device.<br>
2.	Every users has net connection.<br>
3.	Students and parents are familiar with the application find themselves easier to look for tutor.<br>
4.	Teachers is familiar with the application update their profile.<br>


# Chapter 3

### Requirements 

### 3.1 Functional Requirements
  
**There will be two types of users in the project such as,** <br>
1.Student/Guardian <br>
2.Tutor <br>

**`3.1.1 Functional Requirement of Student/Guardian`** <br>

**Functional Requirements of Student/Guardian :** <br>
1.Allow the student/guardian to register by entering the following: <br>
>         ●Name 
>         ●Location 
>         ●Email 
>         ●Contact Number etc. 

 2.Authenticate the student by sending an email to the given email address or by sending a text message on the contact number. <br>
 3.Allow the registered student/guardian to Login. <br>
 4.Students or guardians are able to search the tutors by providing the following: <br>
>       ●Subject 
>       ●Qualification 
>       ●Gender 
>       ●Location 
>       ●Institutions/Organizations 
>       ●Private tuition/ Batch tuition 
 5.Display the List of tutors according to the search criteria given by the student/guardian. <br>
 6.Students/Guardian can see the tutor's location in Google Map. <br>
 7.Allow the student/guardian to send a request to hire a tutor. <br>
 8.Students/Guardian can rate, comment and give reviews to the Tutor for his/her services. <br>

**`3.1.2 Functional Requirement of Tutor`** <br>

1.Allow the tutor to register by entering the following:<br>

>      • Name
>      • Qualication
>      • Experience
>      • Location
>      • Batch Details
>      • Subject
>      • Contact No

2.Authenticate the tutor by sending an email to the given email address or by sending a text message on the contact number. <br>
3.Allow the registered tutor to Login to the system. <br>
4.Tutor has access of the software to edit his/her Profile <br>
5.Tutor can see the students/guardian location in Google Map <br>
6.Allow the tutor to accept/ reject requests from the students. <br>
7.Allow the tutor to talk about the payment with the students. <br>

### 3.2  Non-functional Requirements

**`3.2.1 Performance Requirements:`**
1. The database shall be able to accommodate a minimum of 2000 records of teachers.<br>
2. The software shall support use of multiple users at a time.<br>
3. The searching spread is fast.<br>
There are no specific performance requirements that will affect development.<br>

**`3.2.2 Safety Requirements:`**
1. Hiding the private information. 
2. The database may get crashed at any certain time due to virus or operating system failure.<br>
Therefore, it is required to take the database backup.

**`3.2.3 Security Requirements:`**<br>
Some of the factors that are identified to protect the software from accidental or malicious access, use, modification, destruction or disclosure.

**`3.2.4 Software Quality Attributes:`**
1. The Quality of the System is maintained in such a way so that it can be very user friendly to all the users.<br>
2. The software quality attributes are assumed as under:<br>
-Accurate and hence reliable<br>
-Secured<br>
-Fast speed<br>
-Compatibility<br>



 







