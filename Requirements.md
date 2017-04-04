*FURPS+*

### Requirements Narrative:
* Allow the users to create accounts
* Users must be able to create threads
* Users must be able to edit threads
* Users need to be able to respond to existing threads
* Users need to be able to interact with others in real time via live chat
* Moderators must be able to edit,hide,delete,lock threads

### Requirements User Story:
* As a user, I must should be able to edit threads that I have created in case there was a mistake.
* As a user, I should be able to delete threads
* As a user, I should be able to change my password if i know my current password
* As a user, I need the ability to reset my password in case I forget it completely
* As a user, i need to be able to search for specific topics that interest me



#### FUNCTIONAL REQUIREMENTS (what the program should do?)
* Authentication
* Administrative functions
* User functions
* Registration for new users
* Creation of threads
* Creation of responses
* View all threads
* View the views, timestamps
* Sharing threads in chat
* Widgets
* Profiles
* Unicode/Emoji support
* Chat user list
* Rating
* User/Administrator Analytics



#### USABILITY REQUIREMENTS (what the program should look like?)
* Grid system that displays most popular threads
* View Trends topics/words
* Bug reporting
* Users must be able to create a thread when navigating inside the different topics with a single click
* Users must be able to access their account details with a single click from any page
* Moderators should be able to use specific thread functions a single click when viewing threads


#### RELIABILITY REQUIREMENTS (how reliable the system should be?)
* The program will not be down more than 10 days in a year
* Updating should not take longer than an hour
* Users can report bugs/issues


#### PERFORMANCE REQUIREMENTS (how efficient should the system be?)
* Events should be received and accepted within 500 milliseconds
* Users should receive feedback on any event within 1000 milliseconds


#### SUPPORTABILITY REQUIREMENTS (how easy should the be to support?)
* The Program must be well documented, allowing new programmers to pick up the program and continue development 
* Bug reports that are created by users


#### DESIGN REQUIREMENTS (design constraints?)
* Home page, User Page, Sign in, Sign up, User Profile, User edit
* Logo
* Responsive

#### IMPLEMENTATION REQUIREMENTS (contraints on the way the software is built)
* Should scale to handle 1000 concurrent users

#### INTERFACE REQUIREMENTS (interfaces with other systems?)
* Firechat Plugin

#### PHYSICAL REQUIREMENTS (hardware requirements?)
* T1 Micro

Class Diagram

|        Thread        |        Response        |         User        |
| -------------------- | ---------------------- | ------------------- |
| Title : String <br> Creator : String <br> Message : String <br> Time : DATETIME | Thread : Integer <br> User : Integer <br> Message : String <br> Time : DATETIME | Username : String <br> Date of Birth : DATETIME <br> Creation : DATETIME <br> Bio : String |
