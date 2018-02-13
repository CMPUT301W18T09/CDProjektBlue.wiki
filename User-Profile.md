### User Profile

US 03.01.01


| **Use Case Name**        | **MakeProfile** |
| :-------------: |:-------------:|
| **Participating Actors** | Task Provider, Task Requester |
| **Goal** | Make a profile with a username and contact info (username, email, phone number, full name, password) |
| **Trigger** | Task Provider, Task Requester choose Sign Up option |
| **Precondition** | User doesn't have a profile |
| **Postcondtion** | On success, user has a personalized profile |
| **Basic Flow 1** | System prompts user to input contact info |
| 2 | User enters details|
| 3 | System saves profile |
| 4 | Systems goes to homescreen |
| **Exceptions 2** | If user name is already taken |
| 2.1 | Display error |
| 2.2 | Prompt user to enter different username |


US 03.01.01

| **Use Case Name**        | **EditProfile** |
| :-------------: |:-------------:|
| **Participating Actors** | Task Provider, Task Requester |
| **Goal** | Edit your profile's contact info |
| **Trigger** | User choose Account option from menu |
| **Precondition** | User has a profile |
| **Postcondtion** | On success, user changed their personalized profile |
| **Basic Flow 1** | System prompts user to edit contact info (excluding username) |
| 2 | System shows user current contact info |
| 3 | User enters details |
| 4 | System saves profile |
| 6 | Systems goes to homescreen |
| **Exceptions 1** | If user name is already taken |
| 1.1 | Display error |
| 1.2 | Prompt user to enter different username |

US 03.01.01

| **Use Case Name**        | **SeeProfile** |
| :-------------: |:-------------:|
| **Participating Actors** | Task provider, task requester |
| **Goal** | See a different user's profile |
| **Trigger** | User choose a username (which all are is clickable) |
| **Precondition** | Username is on shown on screen |
| **Postcondtion** | On success, user see selected user's profile |
| **Basic Flow 1** | Selected user's profile shown |
| 2 | User chooses to exit |
| 3 | System goes to previous state |
| **Exceptions 1** | ---|