### Task Bidding

<br>
UC 05.01 

| **Use Case Name**        | **BidOnTask** |
| :---: | :---:|
| **Participating Actors** | Task Provider, Task Requester |
| **Goal** | Make a monetary bid on a given task |
| **Trigger** | Task Provider chooses make bid option |
| **Precondition** | Task has status requested or bidded |
| **Postcondition** | On success, Task Providers bid is shown in a given tasks list of bids |
| **Basic Flow 1** | System displays details for a given task |
| 2 | Task Provider enters a monetary bid value and details of their offering |
| 3 | System records the bid information and notifies the corresponding Task Requester |
| **Exception 2** | If the monetary value is negative |
| 2.1 | System displays an error |
| 2.2 | System returns to step 1 |
| **Related Articles** | US 05.01.01, US 05.03.01 |

<br>
UC 05.02 

| **Use Case Name**        | **ViewProviderBiddedTasks** |
| :---: | :---:|
| **Participating Actors** | Task Provider |
| **Goal** | A list of tasks with status bidded are shown that belong to the Task Provider |
| **Trigger** | Task Provider chooses the view my bids option |
| **Precondition** | There exists at least one task that has been bid on by the Task Provider with status bidded |
| **Postcondition** | On success, all tasks bid on by the Task Provider with status bidded are shown |
| **Basic Flow 1** | System displays the tasks that have been bid on by the given Task Provider  |
| **Exception 1** | If the Task Provider has not made any bids |
| 1.1 | System displays an error |
| 1.2 | System displays an empty result list |
| **Related Articles** | US 05.02.01 |

<br>
UC 05.03

| **Use Case Name**        | **TaskBidNotification** |
| :---: | :---:|
| **Participating Actors** | Task Requester, Task Provider |
| **Goal** | A notification appears to the Task Requester detailing that one of their requested tasks has been bid on |
| **Trigger** | A Task Provider has bid on a task requested by a Task Requester |
| **Precondition** | Task Requester has at least one task that has requested or bidded status |
| **Postcondition** | Task Requester's number of notifications increased by one |
| **Basic Flow 1** | System receives bid information from Task Provider |
| 2 | Corresponding Task Requester receives notification of which task has been bid on |
| **Related Articles** | US 05.03.01 |

<br>
UC 05.04 

| **Use Case Name**        | **ViewRequesterBiddedTasks** |
| :---: | :---:|
| **Participating Actors** | Task Requester |
| **Goal** | A list of tasks with status bidded are shown that belong to the Task Requester |
| **Trigger** | Task Requester filters requested tasks list by bidded option |
| **Precondition** | Task Requester has at least one task requested |
| **Postcondition** | On success, all tasks requested by the Task Requester with status bidded are shown |
| **Basic Flow 1** | System displays tasks that have been requested by the Task Requester with status bidded |
| **Exception 1** | If the Task Requester has no tasks with status bidded |
| 1.1 | System displays an error |
| 1.2 | System returns to requested tasks display |
| **Related Articles** | US 05.04.01 |

<br>
UC 05.05 

| **Use Case Name**        | **ViewRequestedTaskBids** |
| :---: | :---:|
| **Participating Actors** | Task Requester |
| **Goal** | A list of bids for a given task are displayed |
| **Trigger** | Task requester chooses view bids option for a specific task |
| **Precondition** | Task Requester has at least one task requested |
| **Postcondition** | On success, the bids for a given task are displayed |
| **Basic Flow 1** | System displays bids for a chosen task requested by a Task Requester |
| **Exception 1** | If the chosen task has no bids|
| 1.1 | System displays an error |
| 1.2 | System returns to requested tasks display |
| **Related Articles** | US 05.05.01 |

<br>
UC 05.06 

| **Use Case Name**        | **AcceptBid** |
| :---: | :---:|
| **Participating Actors** | Task Requester, Task Provider |
| **Goal** | Accept a bid for a given task |
| **Trigger** | Task requester chooses assign task option |
| **Precondition** | Task Requester has at least one task with status bidded |
| **Postcondition** | Task status is set to assigned, and no other bids exist on that task |
| **Basic Flow 1** | System changes task status to assigned |
| 2 | Task Provider is notified of task assignment |
| 3 | System clears all other bids on the given task |
| **Exception 2** | If the Task Provider no longer exists as a user |
| 1.1 | System displays an error |
| 1.2 | System returns to requested task bids display |
| **Related Articles** | US 05.06.01 |

<br>
UC 05.07

| **Use Case Name**        | **AcceptBid** |
| :---: | :---:|
| **Participating Actors** | Task Requester |
| **Goal** | A given bid is removed from the list of bids for a given task |
| **Trigger** | Task Requester chooses decline bid option |
| **Precondition** | Task Requester has at least one task with status bidded |
| **Postcondition** | On success, the declined bid no longer exists in the bids list for the given task |
| **Basic Flow 1** | System displays bids to Task Requester for given task |
| 2 | Task Requester declines a given bid |
| 3 | System removes bid from list of bids for the given task |
| **Related Articles** | US 05.07.01 |