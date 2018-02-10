### User Profile

US 03.01.01


| **Use Case Name**        | **MakeProfile** |
| :-------------: |:-------------:|
| **Participating Actors** | Task provider, task requester |
| **Goal** | Make a profile with a username and contact info |
| **Trigger** | User choose MakeNewProfile option |
| **Precondition** | User doesn't have a profile |
| **Postcondtion** | On success, user has a personalized profile |
| **Basic Flow 1** | User opens app |
| 2 | System prompts user to log in or make profile |
| 3 | User chooses to make profile |
| 4 | System prompts user to input username and contact info |
| 5 | User chooses to save |
| 6 | System saves profile |
| 7 | Systems goes to homescreen |
| **Exceptions 1** | If user name is already taken |
| 1.1 | Display error |
| 1.2 | Prompt user to enter different username |


US 03.01.01

| **Use Case Name**        | **EditProfile** |
| :-------------: |:-------------:|
| **Participating Actors** | Task provider, task requester |
| **Goal** | Edit a profile with a username and contact info |
| **Trigger** | User choose EditMyProfile option |
| **Precondition** | User has a profile |
| **Postcondtion** | On success, user changed their personalized profile |
| **Basic Flow 1** | System prompts user to log in or make profile |
| 2 | System shows user current username and contact info |
| 3 | User changes text fields |
| 4 | User chooses to save |
| 5 | System saves profile |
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