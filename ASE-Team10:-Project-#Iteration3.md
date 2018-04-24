**Project Name: Explore The World** 
**Submitted By: Team 10 Aravind Sheri, Sharath Koppu, Aditya Soman, Banu Sudheer**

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

**1. Login Page:**
Login Page is the first page of the application where user will be able to login with his username and password and if the user is new to the application he can register with register page or he can login using Google.

**Responsibility and Time Taken:**

Aditya – Designed the Login Page (5 days)
Sharath -  Implemented the login page (8 days)
Bhanu – Tested the login page (5 days)

**2.Registration Page**

New Users will be able to register using the register page where he will he should enter the various details and the basic validations are performed using JavaScript.

**Responsibility and Time Taken:**

Aravind – Design and Implementation of the registration page (5 days)
Bhanu – Tested the registration page with use cases (5 days)

**3. Text to Text Language Translation: **

User will selects the source language where he enters the text in the source language selected and he will select the language in which the entered text to be converted.

**Responsibility and Time Taken:**

Aravind – Design, Implementation and Testing of the translation page (5 days).

**4.Architecture and Wireframe Diagrams: **

Describes the various functionality of the application.

**Responsibility and Time Taken:**
Sharath – Designed wireframes, architecture and blueprint of the project (5 days).

**5.Class and Sequence Diagrams: **
Explains the functionality of the application.
Aditya - Designed the class and sequence diagrams.

**Sprint Burn Down Chart:**
![Sprint BurnDown Chart](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Images/WhatsApp%20Image%202018-02-23%20at%208.57.13%20PM.jpeg)

**#Iteration 2**

**Second Increment Report:**

**Services and API Used:**

1. Yandex API for Text to Text language translation.
2. Firebase for storing the details of the user and email authentication.
3. OCR plugin for extracting text from image.
4. Google maps API for maps and user location and navigation.
5. Geolocation for getting the user current location.
6. Clarifai for visual detection and getting insights from an image.
7. Google API for text to speech of the translated text.

**Detail Design of Features:**

**Wireframes and Mockups:**

**Below are the screenshots for the wireframes and Mockups:**

**1. Home Page**

![Home_wireframe](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/Home_wireframe.png)

**2. OCR Plugin**

![OCR plugin](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/OCR_wireframe.png)

**3. Convert**

![Convert](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/convert_wireframe.png)

**4. Maps**

![Location](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/Location_wireframe.png)

**Architecture Diagrams:**

**1. Class Diagram:**

![Architecture](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/Sprint%20UML.png)

**2. Sequence Diagram:**

![Sequence](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/Sprint%20Sequence.png)

**3. Iteration-2 Architecture Diagram:**

![Architecture](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/iteration2_architecture.png)

**Implementation:**

Created an application using Ionic framework so that the application is runnable in any platform and user friendly. Application has a login page where user will be able to login and use the services provided in the application and user will be able to register and the details are stored in Firebase and email authentication is used for logging into the application.
 
After login into the application tourist will be able to use various services like text to text translation, image prediction, Google Maps and text to speech.

**1. Login Screen:**

User will be able to login into the application using email authentication provided by Firebase API.

![Login](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/login.png)

**2. Registration Screen:**

Registration of a user is done by using by the same login screen, when user provides email and password and clicks register the details will be saved in the Firebase database and the data is fetched when user logins using the email and password set at the time of registration.

![Register](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/Register.png)

**3. Home Page:** 

Home Page contains all the services of the application and tourist can use all the services that are required.

![](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/home_new.png)

**4. OCR Plugin:**

OCR plugin is used to extract text from an image so that tourist can take a picture of an image and convert the text in the image to editable text. User can take a picture using camera of the device and select an existing image so that he can extract meaningful text from the image.

![Choose](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/choose%20photo.png)

![Add image](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/add%20image.png)

![uploaded](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/image%20uploaded%20alert.png)

![OCR detection](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/OCR%20detection.png)

**5. Visual Recognition:**

Visual Recognition is used to get meaningful insights from an image so that tourist will be able to get useful data from an image like a traffic signal which would be useful for better understanding of various situations. User has to choose a file from the device so that he can get insights from the image.

![visual recognition](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/home_new.png)

![visual example](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/Screenshot_20180317-232149.png)

**6. Translation:**

![](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/translate_1.png)

![](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/translate_2.png)

![](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/translate_3.png)

This tab is used to translate the text from tourist native language to the preferred language so that the barrier of communication can be overcome with this service in the application.

**7. Maps:**

Maps is used to locate the location of the tourist so that he can find and track the movements without opening any other application for his location.

![maps](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/home_new.png)

![Location](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/Location.png)

**8. Speech:**

![speech](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/speech.png)

Speech tab is used to translate the text that is translated so that the local people can understand.

**Project Management:**
**Implementation Status Report:**
**Work Completed:**

**1. Login Page:**
Login Page is the first page of the application where user will be able to login with his username and password and if the user is new to the application he can register with Firebase email authentication.

**Responsibility and Time Taken:**

Aditya – Designed the Login and Registration Page (5 days)
Sharath -  Implemented the login and Registration page (5 days)
Bhanu – Tested the login and Registration page (5 days)

**2. Text to Text Language Translation.**
User will selects the source language where he enters the text in the source language selected and he will select the language in which the entered text to be converted.

**Responsibility and Time Taken:**

Aravind – Design, Implementation and Testing of the translation page (5 days).

**3. Architecture and Wireframe Diagrams: Describes the various functionality of the application.**

**4. OCR Plugin: To extract editable text from an image.**
Aditya – Designed the OCR and Camera plugins (5 days)
Aravind -  Implemented the OCR plugin (5 days)
Bhanu – Tested OCR Plugin (5 days)

**5. Image Visualization:**
Aditya – Designed the Visualization of Image Page (5 days)
Sharath -  Implemented and tested Image Visualization using Clarifai (13 days)

**6. Maps:**
Aditya – Designed the Google maps page (5 days)
Aravind -  Implemented the Google Maps (5 days)
Bhanu – Tested the Maps API (5 days)

**7. Language Conversion API’s:**
Sharath -  Implemented, Designed and Tested Language Conversion API’s (5 days).

**8. Text to Speech:**
Aravind - Implemented, Designed and Tested text to speech API(8 days).

**Responsibility and Time Taken:**

Sharath – Designed wireframes, architecture,blueprint and wiki page of the project (5 days)
Aravind – Created project Documentation.

**9. Class and Sequence Diagrams: Explains the functionality of the application.**
Aditya - Designed the class and sequence diagrams.

**Sprint Burndown Chart:**

![Sprint2 burndown](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/Sprint2%20burndown.png)

**#Iteration3 Report:**

**Services and API Used:**

1. Yandex API for Text to Text language translation
2. Firebase for storing the details of the user and email authentication.
3. Google OCR plugin for extracting text from image.
4. Google maps API for maps and user location and navigation.
5. Geolocation for getting the user current location.
6. Clarifai for visual detection and getting insights from an image.
7. Google API for text to speech of the translated text.

**Detail Design of Features:**

**Wireframes and Mockups:**

**Below are the screenshots for the wireframes and Mockups:**

1. Login Page

![Login mock](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/login_mock.png)

2. Home Page

![Home mockup](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/home_mock.png)

3. OCR Plugin

![Google OCR](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/ocr_mock.png)

4. Language Conversion

![Translate](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/translate_mock.png)

5. Maps

![Location](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/location_mock.png)

**Architecture Diagrams:**

1. Class Diagram:
![Class Diagram](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/Sprint%20UML.png)

2. Sequence Diagram:
![Sequence](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/Sprint%20Sequence.png)

3. Iteration-3 Architecture Diagram:
![Architecture](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/Architecture.png)

**Implementation:**

Created an application using Ionic framework so that the application is runnable in any platform and user friendly. Application has a login page where user will be able to login and use the services provided in the application and user will be able to register and the details are stored in Firebase and email authentication is used for logging into the application. 

After login into the application tourist will be able to use various services like text to text translation, image prediction, Google Maps and text to speech

**1. Login Screen:**
User will be able to login into the application using email authentication provided by Firebase API.
![login screen](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/main.png)

**2. Registration Screen:**
Registration of a user is done by using by the same login screen, when user provides email and password and clicks register the details will be saved in the Firebase database and the data is fetched when user logins using the email and password set at the time of registration.

![login](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/login.png)

![image uploaded](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/image%20uploaded.png)

**3. Home Page:** 
Home Page contains all the services of the application and tourist can use all the services that are required.
![Home screen](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/Home.png)

**4. OCR Plugin:**
OCR plugin is used to extract text from an image so that tourist can take a picture of an image and convert the text in the image to editable text. User can take a picture using camera of the device and select an existing image so that he can extract meaningful text from the image.

![OCR](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/OCR.png)

![image upload](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/image%20upload.png)


![image uploaded](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/image%20uploaded.png)

![uploaded image](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/uploaded%20image.png)

![Text extraction](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/text%20extraction.png)

![text conversion](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/text%20conversion.png)

![conversion](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/conversion.png)


**5. Visual Recognition:**
Visual Recognition is used to get meaningful insights from an image so that tourist will be able to get useful data from an image like a traffic signal which would be useful for better understanding of various situations. User has to choose a file from the device so that he can get insights from the image.

![visual detection](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/visual%20detection.png)

![facial detection](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/facial%20recognition.png)

**6. Translation:**
This tab is used to translate the text from tourist native language to the preferred language so that the barrier of communication can be overcome with this service in the application.

![home translate](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/home_translate.png)

![translate text](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/translate_text.png)

**7. Maps:**
Maps is used to locate the location of the tourist so that he can find and track the movements without opening any other application for his location.

![location home](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/home_loc.png)

![location](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/Location.png)

**8. Speech:**
Speech tab is used to translate the text that is translated so that the local people can understand.

![speech](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration2_Images/Speech.png)

**Heroku Cloud Deployment**
The project has been deployed into the Heroku cloud server 

**Heroku Cloud URL: ** 
[Heroku deployment](https://hidden-garden-97186.herokuapp.com/)

**Augmented Reality**

Designed, Developed and implemented the Augmented Reality application with Vuforia and unity. This application will detect the sign posts and convert into the desired language. We have trained the system to detect the word “STOP” and convert into Spanish language

![vuforia unity](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/1.png)

![camera open](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/2.png)

![Detection](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/3.png)

**Testing -**

**Unit Testing:**  
Each and every feature has been validated and is working as expected

**Performance Testing:** 
The performance of the entire project has been evaluated using Yslow tool which has described below

![Performance](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/performance.png)

**Project Management:**

**Implementation Status Report:**

**Work Completed:**

**1. Google OCR**
In the previous iteration we have used Ionic OCR to convert image to text but due to low accuracy, in this iteration we have used Google OCR to convert images to text.

**Responsibility and Time Taken:**

Aravind – Designed, Implemented and tested the OCR image conversion Page (24 days)

**2. Augmented Reality Application: **
Developed Augmented Reality application with Vuforia and Unity. This story should be able to detect the signs and convert them into desired language.

**Responsibility and Time Taken:**
Sharath – Design, Implementation and Testing of the translation page (24 days)

**3. Integrating Augmented Reality with Ionic : **
Describes the integration of Augmented Reality Application with Ionic Framework.
Aditya -  Design, Implementation and Testing the integration of Augmented Reality (24 days)

**4. Unit & Sanity Testing:** 
Bhanu – Validated all sanity and unit test cases for the entire application (16 days)

**Concerns:** 
We are facing issues while integrating the Vuforia-Unity application with Ionic framework

**Github References:** 
[Vuforia unity  Integration](https://github.com/yasirkula/UnityIonicIntegration/blob/master/README.md)

**Future Work:** 
Analysing Twitter Social Media content is the pending story and will be completed in future.

**Sprint Burndown Chart:**
![Sprint 3 burndown](https://raw.githubusercontent.com/sharathk91/Team10ASEProject/master/Documentation/Iteration3_Images/sprint%203%20burndown.png)