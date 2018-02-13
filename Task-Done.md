### Task Done

| **Use Case Name**        | **SetTaskDone** |
| ------------- |:-------------:|
| **Participating Actors** | Task Requestor |
| **Goal** | Change the status of an 'assigned' task to 'done' |
| **Trigger** | Task requestor selects a task and sets its status to done |
| **Precondition** | Task selected belongs to task requestor and has status 'assigned' |
| **Postcondtion** | Task status set to done |
| **Basic Flow 1** | System changes status of task from 'assigned' to 'done' |
| **Exceptions 1** | Task status is not 'assigned' |
| **1.1** | System displays an error |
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