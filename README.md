\# AuditTasks – Power Apps Canvas Application



This repository contains a \*\*finished Microsoft Power Apps Canvas App\*\* created as a portfolio project.



The application demonstrates how Power Platform can be used to design and implement a simple task-based workflow solution for internal teams.



---



\## 🎯 Solution goal



The goal of this solution is to create a simple application where \*\*auditors can submit task requests\*\* to a support team and \*\*track their processing status\*\*.



The solution allows users to:

\- create a new task,

\- save a task as a draft,

\- submit a task for processing,

\- assign a task to a specific support team member,

\- close a task after completion,

\- keep a history of completed tasks.



---



\## 🛠 Used technologies



\- \*\*Microsoft Power Apps (Canvas App)\*\* – user interface and application logic

\- \*\*Dataverse\*\* – data storage for tasks

\- \*\*Power Automate\*\* – concept for simple notifications (not fully implemented)



---



\## 🗄 Data storage



All data is stored in a single \*\*Dataverse table\*\* named `AuditTaskss`.



The table contains the following main fields:

\- Client (ClientID)

\- Task type (TaskType)

\- Start date (StartFrom)

\- Deadline

\- Requester

\- Note

\- Assigned processor (AssignedTo)

\- Task status (Status)

\- Attachment (optional – not functionally implemented)



---



\## 🔄 Task lifecycle



Each task has a status that defines its current stage.



Implemented statuses:

\- \*\*Draft\*\* – task in progress

\- \*\*Submitted\*\* – task submitted for processing

\- \*\*Assigned\*\* – task assigned to a support member

\- \*\*Completed\*\* – task closed



The status changes automatically based on user actions in the application.



---



\## 👥 User roles



\### Auditor

\- creates new tasks,

\- saves tasks as drafts,

\- edits drafts,

\- submits tasks for processing,

\- cannot modify tasks after submission.



\### Admin (administrative support)

\- sees tasks with status \*Submitted\*,

\- assigns tasks to support team members,

\- does not modify task content.



\### Support (processor)

\- sees only tasks assigned to them,

\- views task details,

\- closes tasks after completion.



---



\## 🧩 Application structure



The application is divided into several simple screens:

\- auditor screen (task creation and management),

\- admin screen (task assignment),

\- support screen (task processing),

\- closed tasks screen (archive).



Users work with:

\- \*\*Galleries\*\* (task lists),

\- \*\*Forms\*\* (task details).



---



\## 🔔 Notifications (Power Automate – concept)



Notification logic is designed conceptually but not implemented in the app:

\- admin notification after task submission,

\- support notification after task assignment,

\- confirmation notification after task completion.



Notifications could be delivered via \*\*email\*\* or \*\*Microsoft Teams\*\*.



---



\## ✔ Validation and business logic



\- required fields must be completed before task submission,

\- a task cannot be assigned without selecting a processor,

\- completed tasks are read-only,

\- closed tasks remain stored for future reference.



---



\## 🔒 Security note



This repository does \*\*not\*\* contain:

\- usernames or passwords,

\- API keys or secrets,

\- OAuth tokens.



Authentication and data access are handled by Microsoft Power Platform.



---



\## 📌 Project status



\*\*Status:\*\* Finished

