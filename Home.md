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

TODO:

     * **Finish Geolocation**
     * **Finish Reviews**
     * TA Feedback
     * Intent Tests: Geolocation, Searching, Revisions Where Necessary 
     * Requirements Specification: Revise Use Cases
     * Promotional Video
     * Code Documentation / Complete Javadoc 
     * Complete UML
     * Final Release Plan / Future "Plans"
     * Passwords?
     * Messaging?

DONE:

     * Unit Tests for Model Classes