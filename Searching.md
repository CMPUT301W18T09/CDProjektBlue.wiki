### Searching

US 04.01.01
As a task provider, I want to specify a set of keywords, and search for all tasks, with status: requested or bidded, whose description contains all the keywords.

US 04.02.01
As a task provider, I want search results to show each task with its task requester username, title, status, lowest bid so far (if any).


| **Use Case Name**        | **SearchTasks** |
| :-------------: |:-------------:|
| **Participating Actors** | Task provider |
| **Goal** | Search all tasks with status of requested or bidded with keywords and show task requester's username, title, status, and (if applicable) lowest bid |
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