**Project Name: Explore The World Submitted By: Team 10 Aravind Sheri, Sharath Koppu, Aditya Soman, Banu Sudheer**

**#Iteration1 Report**

**Project Goal and Objectives:**
**Motivation:**
Traveling the world or visiting an unknown place is    always exiting and very refreshing, because of the various local languages communication is the primary problem and traveling is very hard and it makes life difficult over there. Our Application provides a medium to communicate in any language and various other functionalities to make a tourists life easy

**Significance/uniqueness:**
This Application has the important functionality so called a medium to   communicate with local people through text to text conversion and text to speech conversion. In this application Augmented reality is used to convert any image text to normal text and navigation is very easy so that it wouldn’t be any difficulty in navigating the world

**Objective:**
Our Application will reduce the various barriers of a tourist to travel around the world and it will run on any platform to make life easy

**System Features (Added Features):**

1. Application has the main feature as language translation that is either text from user language to text of local language of various regions.
2. User can register or sign in using username and password which are stored in firebase storage.
3. User can register using login page where user should provide username and password and the user details will be stored in firebase.
4. The main feature of our application is to translate the text that is entered by the tourist in the native language and translate the text entered to local language where tourist visited so that communication will not be a barrier.
5. Tourist using the application can locate his position using the maps in the application and use to navigate to various positions.
6. Another important feature of the application is to extract the data from an image so that tourist can take a photo of a text using his phone and provide the photo as input and extract the data that is editable.
7. Another cool feature in the application is image analysis which is very much useful in understanding various traffic signals in various remote areas that are pretty much different and get insights from various images.
8. To over come the barrier of communicating with the local people where they cannot read we added a feature to convert the translated text into voice so that it is easy and understandable to the local people. 


**First Increment Report:**
**Services and API Used:**
•IBM Text to Text language translation.
•Google API for user sign in

**Detail Design of Features:**
**Wireframes and Mockups:**
**Below are the screenshots for the wireframes and Mockups:**
1.![Login wireframe](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Images/WhatsApp%20Image%202018-02-23%20at%209.05.12%20PM.jpeg)
2.![Register wireframe](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Images/WhatsApp%20Image%202018-02-23%20at%209.11.00%20PM.jpeg)
3.![Translation mockup](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Images/WhatsApp%20Image%202018-02-23%20at%209.19.18%20PM.jpeg)

**Architecture Diagrams:**

1.![Class Diagram](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Images/WhatsApp%20Image%202018-02-23%20at%2010.49.34%20AM.jpeg)

2.![Sequence Diagram](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Images/WhatsApp%20Image%202018-02-23%20at%2010.49.34%20AM%20(1).jpeg)

3.![Architecture Diagram](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Images/WhatsApp%20Image%202018-02-23%20at%2010.04.57%20PM.jpeg)

**Testing: Tested the application with the below use cases**

![Testing](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Images/WhatsApp%20Image%202018-02-23%20at%2010.18.12%20PM.jpeg)

**Implementation:**
Created application in WebStorm which has login page and registration page where user can register to use the services provided in the application and also used Google API for sign of user with ease and IBM text to text language conversion. 

**Below are the steps involved in creating the application**

1.Created a project in WebStorm and created Google and IBM text to text language conversion API keys so that we can use in the project to use various services

![Project](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Images/Project.PNG)

2.Created a login page for the user to login and use the various services provided in the application
![Login](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Images/Login.PNG)

3.If the use is new to the application or never used the application he should register using registration page or user can login using Google account
![Registeration](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Images/Register.PNG)

![Register Code](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Images/Register_Code.PNG)

**Google Login:**
We used Google API for using login into the application using Google username and password to make life easy.

![Google Login](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Images/Google_Login.PNG)

![Google Login Code](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Images/Google_Login_code.PNG)

4.After user login into the application he can use all the services that are available in the application. After login the user will redirects to the main page where user has to select language drop down to enter the text and the language he wants to translate the entered text.
![Language Selections](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Images/Languages_Dropdown.PNG)

5.After selecting the languages user will enter the translate button to translate the text which he selected do that the local people can read and understand the situation or the intent of tourist is trying to explain. The text boxes will expand automatically as the  user enters the text so that it wouldn’t be confusing for both of them.

![Translate](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Images/Translated%20Text.PNG)

6.User can contact for any technical help using contact tab and if he wants to know more details of the application and the details of the development he can use the About tab.

7.After the use of various services in the application user can logout ang he will be redirected to the login page so that he can login again if he wants to.

![Logout](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Images/Logout.PNG)

8.User will be redirected to login page after the logout
![Login](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Images/Login.PNG)

**Project Management:**
**Implementation Status Report:**
**Work Completed:**

1.Login Page – Login Page is the first page of the application where user will be able to login with his username and password and if the user is new to the application he can register with register page or he can login using Google.
**Responsibility and Time Taken:**
• Aditya – Designed the Login Page (5 days)
• Sharath -  Implemented the login page (8 days)
• Bhanu – Tested the login page (5 days)
2.Registration Page – New Users will be able to register using the register page where he will he should enter the various details and the basic validations are performed using JavaScript.

**Responsibility and Time Taken:**
• Aravind – Design and Implementation of the registration page (5 days)
• Bhanu – Tested the registration page with use cases (5 days)

3. Text to Text Language Translation: User will selects the source language where he enters the text in the source language selected and he will select the language in which the entered text to be converted.
Responsibility and Time Taken:
• Aravind – Design, Implementation and Testing of the translation page (5 days).

4.Architecture and Wireframe Diagrams: Describes the various functionality of the application.
**Responsibility and Time Taken:**
• Sharath – Designed wireframes, architecture and blueprint of the project (5 days).

5.Class and Sequence Diagrams: Explains the functionality of the application.
• Aditya - Designed the class and sequence diagrams.

**Sprint Burn Down Chart:**
![Sprint BurnDown Chart](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Images/WhatsApp%20Image%202018-02-23%20at%208.57.13%20PM.jpeg)

**#Iteration 2**

