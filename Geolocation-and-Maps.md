### Geolocation and Maps
(ignore below. just template that I copied from other page)
US 04.01.01
US 04.02.01

| **Use Case Name**        | **SearchTasks** |
| :-------------: |:-------------:|
| **Participating Actors** | Task provider |
| **Goal** | Search all tasks with status of requested or bidded with keywords and show task requester's username, title, status, and (if applicable) lowest bid |
| **Trigger** | User choose searchTask option |
| **Precondition** | User knows what keywords they want to look up|
| **Postcondtion** | On success, tasks that with the requirements (proper status and keywords) are displayed |
| **Basic Flow 1** | System prompts task provider to enter
keywords |
| 2 | Task provider submits keywords |
| 3 | System lists matching tasks |
| **Exceptions 1** | If no tasks match keywords |
| 1.1 | Display "No matches" |
| 1.2 | Prompt user to enter keywords |