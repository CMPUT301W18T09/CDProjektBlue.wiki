### Offline Behaviour

| **Use Case Name**        | **StoreTasksLocally** |
| :-------------: |:-------------:|
| **Participating Actors** | Task Requester, Task Provider |
| **Goal** | Store tasks locally when not able to be stored remotely |
| **Trigger** | Task Requester or Task Provider edits, adds or deletes a task |
| **Precondition** | Remote server is unavailable |
| **Postcondtion** | Changes to be made are stored locally to be stored remotely later |
| **Basic Flow 1** | System is unable to reach remote server |
| **2** | System stores changes to a local file |
| **Related Artifacts** | US 08.01.01 |