### Offline Behaviour

| **Use Case Name**        | **StoreTasksLocally** |
| ------------- |:-------------:|
| **Participating Actors** | Task Requestor, Task Provider |
| **Goal** | Store tasks locally when not able to be stored remotely |
| **Trigger** | User edits, adds or deletes a task |
| **Precondition** | Remote server is unavailable |
| **Postcondtion** | Changes to be made are stored locally to be stored remotely later |
| **Basic Flow 1** | User attempts to create, edit or delete a task |
| **2** | System is unable to reach remote server |
| **3** | System stores changes to a local file |
| **Exceptions 1** | --- |
| **2** | --- |
| **Related Artifacts** | US 08.01.01 |