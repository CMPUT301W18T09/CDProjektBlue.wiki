### Task Details

| **Use Case Name**        | **ViewTaskDetails** |
|:---|:---|
| **Participating Actors** | Task Requester, Task Provider |
| **Goal** | View all details for a given task |
| **Trigger** | Task Requester or Task Provider chooses view task option |
| **Precondition** | Task Requester or Task Provider know which task they wish to view |
| **Postcondtion** | On success, task details are displayed |
| **Basic Flow** | System displays details for chosen task |
| **Exceptions** | --- |

<br>

| **Use Case Name**        | **ChangeTaskStatus** |
|:---|:---|
| **Participating Actors** | Task Requester, Task Provider |
| **Goal** | Change task status to one of: requested, bidded, assigned, or done |
| **Trigger** | Task requester requests task, assigns task to Task Provider, confirms task complete, or Task provider bids on task. |
| **Precondition** | Task requester has created a task and Task Provider has bid on or complete the task |
| **Postcondtion** | Task status changes to one of requested, bidded, assigned, or done |
| **Basic Flow** | System changes task status based on task creation, Task Provider bid, Task Provider assignment, and task completion |
| **Exceptions** | --- |
