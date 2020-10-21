# Assignment#2 - Creating dynamic website with PHP and MySQL

## Abstract
The purpose of this project is to create a dynamic website using PHP and MySQL. Website consists of 3 pages. Registration page, Log In page, and Index page. Index page can only be accessed if user is logged in and to register successfully he needs to have a unique username and email address.

## Introduction
As stated in the abstract, purpose of this project is to create a dynamic website. To get started, XAMPP needs to be installed on your device. You can access it easily from their official website and it is completely free. XAMPP is an apache server and it is necessary to run our PHP locally. Once installed, we open XAMPP and from its control panel we run Apache server and MySQL. In our browser, we visit localhost/phpmyadmin/registration.php and we create the database for our project named "Assignment2" and table named "users" which has ID, username, email, and password as the name of the columns. After creating the database, we can proceed to connecting the pages to database.

After that, in C:\xampp\htdocs where we have to create a new folder for our project. I used Atom as my IDE, but this is entirely up to your preferences. In the root directory, we create 3 pages mentioned in the abstract which are: registration.php, login.php and index.php. Furthermore, I created style.css and linked it to other pages as an external css file.

In this project, there are few different forms of validation, in order to make sure every user has its unique email and username. Additionally, people not registered cannot access the index page, so that is another form of validation. Passwords saved in the database are encrypted, in case someone gets unauthorized access to our database, the users' data stays secured. Further details in form of comments as well as the code can be found in the source folder.

Instructions for running the project are located in README.

## Methodology
### Tools used
In developing this website HTML and CSS were of course necessary. PHP and MySQL are used as stated before, to make this website dynamic and XAMPP apache server was used to run PHP locally.
I used Atom (IDE) which assists in writing HTML and CSS, since it helps save time and correct the errors.
### System Requirements 
Having XAMPP and a Web Browser on your device.
### Environmental Requirements
Operating System as preferred: Windows, Mac or Linux.
### Data used

## Results
Result of this project is a functional dynamic website which also included validation, authorization and password encryption in the build-up.
## Conclusion
In this project PHP and MySQL were used alongside some basic HTML and CSS in order to create a dynamic website.

## Future Work 
Purpose of this project was making a dynamic website so not much attention was pointed towards the design of the website, so for the future work, styling of the website can be upgraded and some content better organized.

## References 
https://stackoverflow.com/
https://www.w3schools.com/

