Welcome to the CDProjektBlue wiki!

# Project Components

### Part 2

1. [Requirements](Release-Plan#requirements) can be viewed on a user story category basis for their individual specifications. 

2. [User Interface and Storyboard](User-Interface-and-Storyboard)

3. [Release Planning](Release-Plan)

4. [Glossary and Information Resources](Glossary-and-Information-Sources)


### Part 3

1. Regarding mentor feedback:
    * Any links that can be made relative have been made so
    * Images were added to the wiki repository
    * Length and detail of the Glossary has been improved
    * Storyboard: hands removed, included two way arrows

2. [Object-Oriented Analysis and Design](UML)

3. Unit tests can be found [here](/CMPUT301W18T09/CDProjektBlue/tree/master/app/src/androidTest/java/cmput301w18t09/orbid). In coordination with the rubric, unit tests were only done for "model" classes. In particular, only two model classes exist that have functions that required testing. Those are the Task class and the User class. All other model classes did not have functions that should be unit tested.


### Part 4

1. Regarding mentor feedback:
     * Model classes have been highlighted in UML
     * Composition association has been resolved in UML between Bid and User class (changed to aggregation)

2. Code base:
     * More than half of requirements implemented
     * Limit/error/boundary checking exists for user input parameters 
     * Has server connectivity
     * Error checking (try/catch) exists for all server calls
     
3. [Code documentation (JavaDoc)](http://htmlpreview.github.com/?https://github.com/CMPUT301W18T09/CDProjektBlue/blob/master/doc/Javadoc/index.html)

4. Test Cases:
     * [Unit Tests](/CMPUT301W18T09/CDProjektBlue/tree/master/app/src/androidTest/java/cmput301w18t09/orbid)
     * [Intent Tests](/CMPUT301W18T09/CDProjektBlue/tree/master/app/src/androidTest/java/cmput301w18t09/orbid)
     * Note: could not find any documentation supporting access outside of application with *only* Robotium or Espresso. Thus, intent tests could not be preformed for Photograph related use cases
     * Note: if the emulator your run the intent tests on does not have updated Google Play Services, then a dialog box suggesting an update (created by the device, not our app) may override the current view on the screen, causing intent tests to fail since the underlying views cannot be accessed. If the dialog appears on your emulator, click outside the dialog box to dismiss it and have the tests continue to completion.

5. [Object Oriented Design (UML)](UML)

6. [Revised Release Plan](Release-Plan#Revised-Release-Plan)

7. [Reuse Statement](Reuse-Statement)

### Part 5

Please note that some of the link below direct you to the "Final" branch of the repository and *not* master.

1. Regarding Mentor Feedback:
    * The User Interface has been overhauled to provide a better experience for the user
    * Connectivity issues have been addressed 

2. Code Base:
    * All requirements implemented
    * Complete connectivity to the server
    * Limit/error checking exists throughout the code for boundaries and exceptions
    * Code is in coordination with the textual use cases provided in the wiki

3. Code Documentation:
    * [Javadoc](http://htmlpreview.github.com/?https://github.com/CMPUT301W18T09/CDProjektBlue/blob/Final/doc/Javadoc/index.html) exists for model classes (Task, Review, Bid, User) and some other classes
    * Code comments exist throughout 

4. Test Cases: 
    * [Unit Tests](/CMPUT301W18T09/CDProjektBlue/tree/Final/app/src/androidTest/java/cmput301w18t09/orbid)
    * [Intent Tests](/CMPUT301W18T09/CDProjektBlue/tree/Final/app/src/androidTest/java/cmput301w18t09/orbid)
    * You will notice that all geolocation use cases are supported by our intent tests :)
    * Note: could not find any documentation supporting access outside of application with *only* Robotium or Espresso. Thus, intent tests could not be preformed for Photograph related use cases. Moreover, we could not establish a way to provide a "mock" photo so photo viewing could not be performed as an intent test
    * Note: if the emulator you run the intent tests on does not have updated Google Play Services, then a dialog box suggesting an update (created by the device, not our app) may override the current view on the screen, causing intent tests to fail since the underlying views cannot be accessed. If the dialog appears on your emulator, click outside the dialog box to dismiss it and have the tests continue to completion. To prevent this, an emulator (like Nexus 5X API 26) with *Google Play Store* and *Google Play package* would work for intent testing our application.

5. Requirement Specifications:
    * You will find that the requirements are numbered and have explicit mapping to user stories. As well, the ["Wow" factor]("Wow"-Factor) has been documented and all requirements have been implemented in code in coordination with their use cases.
    * [User Stories](User-Stories)
    * [Requirements](Release-Plan#requirements)
    * [Task Basics](Use-Cases%3A-Task-Basics)
    * [Task Details](Use-Cases%3A-Task-Details)
    * [User Profile](Use-Cases%3A-User-Profile)
    * [Task Bidding](Use-Cases%3A-Task-Bidding)
    * [Searching](Use-Cases%3A-Searching)
    * [Task Assignment](Use-Cases%3A-Task-Assigned)
    * [Task Done](Use-Cases%3A-Task-Done)
    * [Photographs](Use-Cases%3A-Photographs)
    * [Geolocation](Use-Cases%3A-Geolocation-and-Maps)
    * [Reviews](Use-Cases%3A-Reviews) (An explanation can be found in the ["Wow" Factor]("Wow"-Factor) page

6. [Object Oriented Design (UML)](UML)

7. [Final/Future Release Plan](Release-Plan)
    * Please note, this does not contain a schedule like previous release plans as all work has now been completed. Instead, we provide a small section about potential and future improvements to the application.

8. [Reuse Statement](Reuse-Statement)

9. [Video Demo](https://www.youtube.com/watch?v=rqD6FyOW4rY) The video covers the following **key points** of the application:
    * Adding and editing tasks, including specifying the *location* of a task and viewing photographs ([Task Basics](Use-Cases%3A-Task-Basics), [Geolocation](Use-Cases%3A-Geolocation-and-Maps), [Photographs](Use-Cases%3A-Photographs))
    * Finding and viewing tasks ([Searching](Use-Cases%3A-Searching), [Task Details](Use-Cases%3A-Task-Details))
    * Making bids on tasks and accepting task bids ([Task Bidding](Use-Cases%3A-Task-Bidding))
    * Fulfilling requests ([Task Assigned](Use-Cases%3A-Task-Assigned), [Task Done](Use-Cases%3A-Task-Done))
    * Examining user reviews/ratings ([Reviews / "Wow" Factor](Use-Cases%3A-Reviews))
    * Although it was not explicitly stated that offline behaviour is a component, we left that as such because we did not feel it was a *key point* of the application, but rather supplementary to the application, and was more a "quality of life" improvement for the users. E.g., perhaps the user loses connection momentarily while adding a task, they need not know the offline functionality is working behind the scenes. Instead, we chose to cover the **most important Use Cases** with either audio explanation or direct use of the application through video capture.  
    * The video leaves out the technical information by not mundanely iterating through each minuscule feature of the app. It instead provides an engaging way to intrigue a **potential customer** by *combining* app usage and live acting to keep the video interesting and maintain the viewers attention. For instance, a customer cares more about the general functionality of the app, and not necessarily how to navigate the menus.
    * Most importantly, the video demo conveys the general purpose of the application and provides reasons for why someone might use it. 
    * Note: The textual transcription of the video is available both as closed captioning on the video and also in the video description.