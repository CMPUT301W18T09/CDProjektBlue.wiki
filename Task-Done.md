### Task Done

| **Use Case Name**        | **SetTaskDone** |
| ------------- |:-------------:|
| **Participating Actors** | Task Requester |
| **Goal** | Change a task status from assigned to done |
| **Trigger** | Task Requester selects Completed option |
| **Precondition** | Task Requester request list has been filtered by assigned tasks |
| **Postcondtion** | The given task status is set to 'done' |
| **Basic Flow 1** | System changes status of task from 'assigned' to 'done' |
| **Related Artifacts** | US 07.01.01 |

<br>

| **Use Case Name**        | **RelistTask** |
| ------------- |:-------------:|
| **Participating Actors** | Task Requestor |
| **Goal** | Change the status of an 'assigned' task to 'requested' |
| **Trigger** | Task requestor selects a task and sets its status to 'requested' |
| **Precondition** | Task selected belongs to task requestor and has status 'assigned' |
| **Postcondtion** | Task status set to 'requested' |
| **Basic Flow 1** | Requestor selects task with status 'assigned' |
| **2** | System changes the status to 'requested' |
| **Exceptions 1** | Task status is not 'assigned' |
| **1.1** | System displays an error |
| **Related Artifacts** | US 07.02.01 |