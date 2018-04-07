### Completed Release Plan / Future Planning

At this point, the application is completed and all of the following requirements have been implemented:
  * [Task Basics](Use-Cases%3A-Task-Basics)
  * [Task Details](Use-Cases%3A-Task-Details)
  * [User Profile](Use-Cases%3A-User-Profile)
  * [Task Bidding](Use-Cases%3A-Task-Bidding)
  * Elastic Search
  * [Task Assignment](Use-Cases%3A-Task-Assigned)
  * [Task Done](Use-Cases%3A-Task-Done)
  * [Photographs](Use-Cases%3A-Photographs)
  * [Geolocation](Use-Cases%3A-Geolocation-and-Maps)
  * [Searching](Use-Cases%3A-Searching)
  * Offline Behaviour
  * [Reviews](Use-Cases%3A-Reviews)

With that in mind, there is no "structured" (formatted in a table) release plan to provide, as is seen below for older release plans. Instead, we provide here some ideas for **future** planning.

#### Messaging system

This would allow users to communicate over the application, potentially improving user information security. For instance, users then would not be required to provide their e-mail or phone numbers for others to see. Instead, they could use the messaging system to talk with other requesters/providers to coordinate meeting times or payments.

#### Payment System

This would allow users to conveniently integrate their banking accounts to provide secure payments. Moreover, payments could be set up prior to completing a task. This way, providers would not fear potentially not receiving a payment from he requester. As well, it would provide users with a way to log their transactions with other individuals using the app.

#### Expanding Platforms

The app could be improved further by also expanding to multiple platforms. For instance, we could write web applications or desktop applications for windows. Likewise, an iOS version could be created. By doing this, we would reach a broader range of individuals, increasing the number of people who use the app.

#### Task Provider Groups

Groupings could be added for providers. This way, a "Group Manager" could manage a number of Task Providers and assign tasks to them. This would increase productivity and overall organization for businesses who operate through the application. For instance, if a plumbing company often uses the app, their tasks could be organized, scheduled, and assigned to employees through the app.


#### Task Categories 

A way to increase the organization of the tasks put onto the app is to have pre-defined categories. In this way, users could increase the quality of their search results by searching or filtering tasks by categories. For example, all trades type tasks (plumbing, woodworking) could be categorized together. Likewise, all tasks involving animals/pets could be categorized.


<br>
<br>
### Revised Release Plan (OLD)

Completed User Story Categories
  * [Task Basics](Use-Cases%3A-Task-Basics)
  * [Task Details](Use-Cases%3A-Task-Details)
  * [User Profile](Use-Cases%3A-User-Profile)
  * [Task Bidding](Use-Cases%3A-Task-Bidding) - Except Notifications
  * Elastic Search
  * [Task Assignment](Use-Cases%3A-Task-Assigned)
  * [Task Done](Use-Cases%3A-Task-Done)
  * [Photographs](Use-Cases%3A-Photographs)

#### TODO
| **Project Part** | **Week** | **Modules to Complete** | **Internal Deadline** |
|:---:|:---:|:---:|:---:|
| Part 5 | 4 | [Searching](Use-Cases%3A-Searching), [Geolocation](Use-Cases%3A-Geolocation-and-Maps), [Task Bidding Notifications](Use-Cases%3A-Task-Bidding), Offline Behaviour  | Mar. 22 |
| Part 5 | 5 | "Wow" Factor | Mar. 29 |
| Part 5 | 6 | User Interface Overhaul | Apr. 05 |


### Release Plan (OLD)

| **Project Part** | **Week** | **Modules to Complete** | **Internal Deadline** |
|:---:|:---:|:---:|:---:|
| Part 4 | 0 | XML | Feb. 22 |
| Part 4 | 1 | [Task Basics](Use-Cases%3A-Task-Basics), [Task Details](Use-Cases%3A-Task-Details), [User Profile](Use-Cases%3A-User-Profile) | Mar. 01 |
| Part 4 | 2 | [Task Basics](Use-Cases%3A-Task-Basics), [Searching](Use-Cases%3A-Searching), Elastic Search | Mar. 08|
| Part 4 | 3 | Offline Behaviour, [Task Bidding](Use-Cases%3A-Task-Bidding)| Mar. 15 |
| Part 5 | 4 | [Task Assignment](Use-Cases%3A-Task-Assigned), [Photographs](Use-Cases%3A-Photographs), [Geolocation](Use-Cases%3A-Geolocation-and-Maps) | Mar. 22 |
| Part 5 | 5 | [Task Done](Use-Cases%3A-Task-Done), [Wow Factor ](%22Wow%22-Factor)| Mar. 29 |
| Part 5 | 6 | [Wow Factor](%22Wow%22-Factor) | Apr. 05 |

Note: Each internal deadline is a Thursday.

Each week has a number of modules to be completed. Modules that take two weeks to complete will be reviewed by the team at the end of the first week, and revisions will be made in the second week. Each module has potentially many use cases. You can find associated use cases for each module in the [requirements](Release-Plan#requirements) table below. Please note the direct mapping between requirements to release plan deadlines. The idea is to have all uses cases for any module implemented and working by the end of the respective weekly deadlines. That is, by each deadline, there will be working software to be presented to our mentor.

Work directly related to application implementation has been split into "modules". That is, the release plan refers directly to, and only to, code-dependent portions of the project. For the purpose of this release plan, components like code documentation or test cases are not included as we consider them principle to each module, and should not be an independent component of the release plan. 

Modules that were regarded as being of higher importance to the functionality of the app are assigned to be worked on first and foremost. We found that the most "risky" components of the application were those that were cornerstones of the user experience, and so they have been prioritized to be completed by the Project Part 4 deadline. Notably, in coordination with the Project Part 4 requirements, ElasticSearch and Offline Behaviour will also have been implemented by the deadline to facilitate server connectivity.

An image of the release plan with a more sophisticated view of the timeline has been provided [here](https://github.com/CMPUT301W18T09/CDProjektBlue/blob/master/doc/ReleasePlan.png?raw=true) for your convenience.


### Requirements

| **Use Case Category** | **Use Case Number** | **Use Case Name** | **Use Case Dependencies** |
|:---:|:---:|:---:|:---:|
| [Task Basics](User-Stories#task-basics) | [UC 01.01.01](Use-Cases%3A-Task-Basics#addtask) | [AddTask](Use-Cases%3A-Task-Basics#addtask) ||
| [Task Basics](User-Stories#task-basics) | [UC 01.02.01](Use-Cases%3A-Task-Basics#viewtasklist) | [ViewTaskList](Use-Cases%3A-Task-Basics#viewtasklist) | [UC 01.01.01](Use-Cases%3A-Task-Basics#addtask) |
| [Task Basics](User-Stories#task-basics) | [UC 01.03.01](Use-Cases%3A-Task-Basics#edittask) | [EditTask](Use-Cases%3A-Task-Basics#edittask) |[UC 01.01.01](Use-Cases%3A-Task-Basics#addtask), [UC 01.02.01](Use-Cases%3A-Task-Basics#viewtasklist) |
| [Task Basics](User-Stories#task-basics) | [UC 01.04.01](Use-Cases%3A-Task-Basics#deletetask) | [DeleteTask](Use-Cases%3A-Task-Basics#deletetask) | [UC 01.01.01](Use-Cases%3A-Task-Basics#addtask) |
| [Task Details](Use-Cases%3A-Task-Details) | [UC 02.01.01](Use-Cases%3A-Task-Details#viewtaskdetails) | [ViewTaskDetails](Use-Cases%3A-Task-Details#viewtaskdetails) | [UC 01.01.01](Use-Cases%3A-Task-Basics#addtask) |
| [User Profile](Use-Cases%3A-User-Profile) | [UC 03.01.01](Use-Cases%3A-User-Profile#makeprofile)| [MakeProfile](Use-Cases%3A-User-Profile#makeprofile) ||
| [User Profile](Use-Cases%3A-User-Profile) | [UC 03.02.01](Use-Cases%3A-User-Profile#editprofile)| [EditProfile](Use-Cases%3A-User-Profile#editprofile) | [UC 03.01.01](Use-Cases%3A-User-Profile#makeprofile) |
| [User Profile](Use-Cases%3A-User-Profile) | [UC 03.03.01](Use-Cases%3A-User-Profile#viewprofile)| [ViewProfile](Use-Cases%3A-User-Profile#viewprofile) | [UC 03.01.01](Use-Cases%3A-User-Profile#makeprofile) |
| [Searching](Use-Cases%3A-Searching) | [UC 04.01.01](Use-Cases%3A-Searching#searchtasks) | [SearchTasks](Use-Cases%3A-Searching#searchtasks) |[UC 01.01.01](Use-Cases%3A-Task-Basics#addtask) |
| [Task Bidding](Use-Cases%3A-Task-Bidding) | [UC 05.01.01](Use-Cases%3A-Task-Bidding#bidontask) | [BidOnTask](Use-Cases%3A-Task-Bidding#bidontask) | [UC 01.01.01](Use-Cases%3A-Task-Basics#addtask), [UC 02.01.01](Use-Cases%3A-Task-Details#viewtaskdetails) |
| [Task Bidding](Use-Cases%3A-Task-Bidding) | [UC 05.02.01](Use-Cases%3A-Task-Bidding#viewproviderbiddedtasks) | [ViewProviderBiddedTasks](Use-Cases%3A-Task-Bidding#viewproviderbiddedtasks) | [UC 05.01.01](Use-Cases%3A-Task-Bidding#bidontask) |
| [Task Bidding](Use-Cases%3A-Task-Bidding) | [UC 05.03.01](Use-Cases%3A-Task-Bidding#taskbidnotification) | [TaskBidNotification](Use-Cases%3A-Task-Bidding#taskbidnotification) | [UC 05.01.01](Use-Cases%3A-Task-Bidding#bidontask) |
| [Task Bidding](Use-Cases%3A-Task-Bidding) | [UC 05.04.01](Use-Cases%3A-Task-Bidding#viewrequesterbiddedtasks) | [ViewRequesterBiddedTasks](Use-Cases%3A-Task-Bidding#viewrequesterbiddedtasks) | [UC 05.01.01](Use-Cases%3A-Task-Bidding#bidontask) |
| [Task Bidding](Use-Cases%3A-Task-Bidding) | [UC 05.05.01](Use-Cases%3A-Task-Bidding#viewrequestedtaskbids) | [ViewRequestedTaskBids](Use-Cases%3A-Task-Bidding#viewrequestedtaskbids) | [UC 05.01.01](Use-Cases%3A-Task-Bidding#bidontask) |
| [Task Bidding](Use-Cases%3A-Task-Bidding) | [UC 05.06.01](Use-Cases%3A-Task-Bidding#acceptbid) | [AcceptBid](Use-Cases%3A-Task-Bidding#acceptbid) | [UC 05.05.01](Use-Cases%3A-Task-Bidding#viewrequestedtaskbids) |
| [Task Bidding](Use-Cases%3A-Task-Bidding) | [UC 05.07.01](Use-Cases%3A-Task-Bidding#declinebid) | [DeclineBid](Use-Cases%3A-Task-Bidding#declinebid) | [UC 05.05.01](Use-Cases%3A-Task-Bidding#viewrequestedtaskbids) |
| [Task Assigned](Use-Cases%3A-Task-Assigned) | [UC 06.01.01](Use-Cases%3A-Task-Assigned#viewproviderassignedtasklist) | [ViewProviderAssignedTaskList](Use-Cases%3A-Task-Assigned#viewproviderassignedtasklist) | [UC 05.06.01](Use-Cases%3A-Task-Bidding#acceptbid) |
| [Task Assigned](Use-Cases%3A-Task-Assigned) | [UC 06.02.01](Use-Cases%3A-Task-Assigned#viewrequesterassignedtasklist) | [ViewRequesterAssignedTaskList](Use-Cases%3A-Task-Assigned#viewrequesterassignedtasklist) | [UC 05.06.01](Use-Cases%3A-Task-Bidding#acceptbid) |
| [Task Done](Use-Cases%3A-Task-Done) | [UC 07.01.01](Use-Cases%3A-Task-Done#settaskdone) | [SetTaskDone](Use-Cases%3A-Task-Done#settaskdone) | [UC 05.06.01](Use-Cases%3A-Task-Bidding#acceptbid) |
| [Task Done](Use-Cases%3A-Task-Done) | [UC 07.02.01](Use-Cases%3A-Task-Done#reposttask) | [RepostTask](Use-Cases%3A-Task-Done#reposttask) | [UC 05.06.01](Use-Cases%3A-Task-Bidding#acceptbid) |
| [Photographs](Use-Cases%3A-Photographs) | [UC 09.01.01](Use-Cases%3A-Photographs#addtaskphotograph) | [AddTaskPhotograph](Use-Cases%3A-Photographs#addtaskphotograph) |[UC 01.01.01](Use-Cases%3A-Task-Basics#addtask) |
| [Photographs](Use-Cases%3A-Photographs) | [UC 09.02.01](Use-Cases%3A-Photographs#viewtaskphotograph) | [ViewTaskPhotograph](Use-Cases%3A-Photographs#viewtaskphotograph) | [UC 02.01.01](Use-Cases%3A-Task-Details#viewtaskdetails) |
| [Geolocation](Use-Cases%3A-Geolocation-and-Maps) | [UC 10.01.01](Use-Cases%3A-Geolocation-and-Maps#specifytasklocation) | [SpecifyTaskLocation](Use-Cases%3A-Geolocation-and-Maps#specifytasklocation)| [UC 01.01.01](Use-Cases%3A-Task-Basics#addtask) |
| [Geolocation](Use-Cases%3A-Geolocation-and-Maps) | [UC 10.02.01](Use-Cases%3A-Geolocation-and-Maps#viewtasklocation) | [ViewTaskLocation](Use-Cases%3A-Geolocation-and-Maps#viewtasklocation) | [UC 02.01.01](Use-Cases%3A-Task-Details#viewtaskdetails) |
| [Geolocation](Use-Cases%3A-Geolocation-and-Maps) | [UC 10.03.01](Use-Cases%3A-Geolocation-and-Maps#recenttaskmapview) | [RecentTaskMapView](Use-Cases%3A-Geolocation-and-Maps#recenttaskmapview) | [UC 10.02.01](Use-Cases%3A-Geolocation-and-Maps#viewtasklocation) |