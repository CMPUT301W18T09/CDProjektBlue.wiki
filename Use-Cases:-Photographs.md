### AddTaskPhotograph

| **Use Case Number** | **UC 09.01.01** |
| :-------------: |:-------------:|
| **Participating Actors** | Task Requester |
| **Goal** | Task requester adds one or more photographs to a task |
| **Trigger** | Task Requester chooses add photograph option |
| **Precondition** | Task Requester has a photograph they wish to add to the task |
| **Postcondition** | A photograph is added to the task |
| **Basic Flow 1** | Task Requester adds photograph(s) to be included with task  |
| 2 | System adds chosen photographs to task  |
| **Exception 2** | If the photograph exceeds the maximum size |
| 2.1 | System displays an error message |
| 2.2 | System returns to step 1 |
| **Related Artifacts** | US 09.01.01, US 09.03.01  |

### ViewTaskPhotograph

| **Use Case Number** | **UC 09.02.01** |
| :-------------: |:-------------:|
| **Participating Actors** | Task Requester, Task Provider |
| **Goal** | A list of photographs for a task is viewable |
| **Trigger** | Task Requester or Task Provider chooses view photograph option |
| **Precondition** | The task has at least one photograph to be viewed |
| **Postcondition** | A photograph is displayed |
| **Basic Flow 1** | System displays the chosen photograph for a particular task |
| **Related Artifacts** | US 09.02.01  |
