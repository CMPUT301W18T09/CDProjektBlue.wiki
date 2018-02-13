### Task Basics

| **Use Case Name**        | **AddTask** |
| ------------- |:-------------:|
| **Participating Actors** | Task requestor |
| **Goal** | Task Requestor adds a task to their list of tasks |
| **Trigger** | Task Requestor chooses the Add Task option on the My Listings page |
| **Precondition** | Task requestor has task in mind to add |
| **Postcondtion** | Task is added to the list of tasks for task requestor |
| **Basic Flow 1** | System prompts task requestor for a task title, description and photograph(s) (starting bid?) |
| **2** | Task requestor submits title, description,, and photograph(s) |
| **3** | System checks size of photograph if it was provided |
| **4** | System sets status of task to requested |
| **Exception 2** | If details are missing from the task |
| **2.1** | System displays an error message |
| **2.2** | System returns to step 2 |
| **Exception 3** | If the photograph exceeds the maximum size |
| **3.1** | System displays error message |
| **3.2** | System returns to step 1 |
| **Related Artifacts** | US 01.01.01, US 09.01.01, US 09.03.01 |

<br>

| **Use Case Name**        | **ViewTaskList** |
| ------------- |:-------------:|
| **Participating Actors** | Task requestor |
| **Goal** | Task requestor views a list of all of their tasks |
| **Trigger** | Task requestor chooses the view list option |
| **Precondition** | Task requestor has a list of tasks |
| **Postcondtion** | List of tasks is shown to task requestor |
| **Basic Flow 1** | System shows the list of all tasks that belong to the task requestor |
| **Exceptions 1** | --- |
| **Related Artifacts** | US 01.02.01 |

<br>

| **Use Case Name**        | **EditTaskDetails** |
| ------------- |:-------------:|
| **Participating Actors** | Task Requestor |
| **Goal** | Task requestor edits their title or description of their task |
| **Trigger** | Task requestor chooses the edit detail option of a task |
| **Precondition** | Task requestor must know what task they want to edit and what details to change |
| **Postcondtion** | The task details are updated |
| **Basic Flow 1** | Task requestor is presented with the existing details of the task |
| **2** | Task requestor can edit any of the details |
| **3** | System updates the task with the new details |
| **Exceptions 1** | Task requestor edits title to be blank |
| **1.2** | System returns an error and returns to step 1 |
| **2** |
| **Related Artifacts** | US 01.03.01 |

<br>

| **Use Case Name**        | **DeleteTask** |
| ------------- |:-------------:|
| **Participating Actors** | Task requestor |
| **Goal** | Task requestor deletes one of their tasks |
| **Trigger** | Task requestor chooses to delete a task |
| **Precondition** | The task must exist |
| **Postcondtion** | The task ceases to exist |
| **Basic Flow 1** | Task requestor selects task to delete |
| **Exceptions 1** | --- |
| **Related Artifacts** | US 01.04.01 |