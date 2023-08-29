
# HR POWER PLATFORM

## 1)Introduction

HR Platform is a comprehensive online platform aimed at effectively managing workforce and human resources processes. This platform enables company employees to maintain activity and task tracking, ensuring continuous and planned communication. This report meticulously documents the development process and core objectives of the HR Platform.

### Project Purpose and Objectives
The fundamental purpose of the HR Platform project is to facilitate the organization of employees. Departing from the complexity of traditional human resources management and paper-based procedures, the platform strives to achieve the following objectives:

**a. Efficiency and Convenience:** HR Platform allows for the digital management of routine human resources processes such as updating employee information, submitting leave requests, and managing budget permissions. This leads to faster, error-free, and efficient execution of tasks.

**b. Data-Informed Decisions:** The platform empowers employers and managers to make data-driven decisions by providing access to workforce data. Informed decisions can be made concerning employee performance, task allocation, annual leave planning, team scheduling, and other related aspects.

**c.Collaboration and Communication:** HR Platform enhances communication between employees and managers. Transparent and regular communication can be established for matters like leave requests, performance objectives, and feedback.

**d. Centralization of Human Resources Processes:** HR Platform streamlines the management of all human resources processes from a centralized point, reducing complexity and enhancing consistency.

The aim of HR Platform is to ensure a better work experience for employers and employees alike, optimize human resources processes, and contribute to the sustainable growth of organizations.

## 2)Project Design

## a-Utilized Technologies:

In the project, backend development was carried out using the** C# **programming language. In this section, database operations, business logic, and services were coded in the C# language. Tools like** Entity Framework **were employed to establish database entities and relationships. Similarly, frontend development was accomplished using **Angular**. The **TypeScript** programming language was utilized for creating the user interface and designing interactive components. This way, integration of distinct technologies was achieved for both the backend and frontend aspects of the project.

Methods developed with C# and Entity Framework on the backend were employed to manage database operations. These methods were utilized to create, update, delete, and establish relationships among database entities. The robust and comprehensive structures of C# facilitated the systematic execution of data management and business logic.

On the frontend, Angular and TypeScript played pivotal roles in crafting the user interface. TypeScript, with its potent type system and enhanced error-catching capabilities, improved the development process. Angular's component-based architecture offered a modular approach, enabling the systematic creation of different parts of the user interface.

In conclusion, during the project's design phase, C# and Entity Framework managed the backend, while Angular and TypeScript were used to create an interactive and user-friendly frontend interface. This combination of technologies was efficiently integrated to meet the project's requirements and objectives.

## b-User Interface (UI) Design and Enhancing User Experience

**Page Layouts, Color Palette, Icons**
Incorporating the user interface (UI) design and enhancing user experience were key aspects of the ccess. This involved meticulous attention to page layouts, color palettes, and icons, all aimed at creating an intuitive and visually appealing platform.

**Page Layouts:** The arrangement of elements across the pages was thoughtfully crafted to ensure logical flow and ease of navigation. Each page’s layout was optimized to present information and features in a clear and organized manner. The goal was to create a user-friendly environment that allows users to quickly ccess the desired functionalities without confusion.

Check for Figma Design:
https:https://www.figma.com/file/UuyHKmKUd8t37MLCsUDwpk/HrPlatformCeren?type=design&node-id=0-1&mode=design&t=RVKCp3cHKSl3eNRx-0

**Color Palette:** The selection of a harmonious color palette played a significant role in shaping the platform’s visual identity. Colors were chosen to evoke specific emotions and associations while ensuring readability and contrast. The color scheme was consistently applied throughout the platform to maintain coherence and establish a recognizable brand presence.

## 3)Development

**Titles**

**1-Managment**                     
* Head Manager                        
* Project Manager                  
* Human Resource
**2-Development**
* Team  Leader
* Senior|Junior|Intern

**Authorization Order**
-Human Resource( Corporate Authority)
-Head Manager> Project Manager> Team Leader > Senior| Junior|Intern

### UserTasks

**1)Human Resources( Corporate Authority):**
* 1.1 Purchases the application
* 1.2 Makes and edits Employee entries
* 1.3 Announcement assigns, displays
* 1.4 Ranks 1st in budget and dayoff approvals
* 1.5 Change personal information and title information on their profile
* 1.6 Can chat

**2)Head Manager**
* 2.1 Has access to reporting
* 2.2 Ranks 2nd in budget and dayoff approvals
* 2.3 Announcement assigns, displays
* 2.4 Change personal information on their profile
* 2.5 Can chat

**3)Project Manager**
* 3.1 Creates software teams 
* 3.2 Task assigns
* 3.3 Announcement assigns, displays
* 3.4 Can track ToDo's of employees
* 3.5 Ranks 3rd in budget and dayoff approvals
* 3.6 Has access to reporting
* 3.7 Can change personal information on their profile
* 3.8 Can chat

**4)Team Leader**
* 4.1 Task assigns
* 4.2 Announcement assigns, displays
* 4.3 Can track ToDo's of employees
* 4.4 Has access to reporting
* 4.5 Change personal information on their profiles
* 4.6 Budget and DayOff Demand
* 4.7 Can chat

**5)Senior| Junior | Intern**
* 5.1 Sets ToDo progress
* 5.2 Displays announcements
* 5.3 Change personal information on their profile
* 5.4 Budget and DayOff Demand
* 5.5 Can Chat

### UserStories
**1)Human Resources( Corporate Authority)**

**1.1 Purchases the Application**

As HR (Corporate Authority), I would like to open and use an account for my company on this platform. I would like to enter company profile and card information in a practical way.

**1.2 Makes and edits Employee entries**

As HR (Corporate Authority), I want to fill in the information of the employees in the company in two different categories: personal information and title information. Only I can make changes to the title information, while the personal information can be changed by me and the employees.

**1.3 Announcement assigns, displays**

As HR (Corporate Authorized), I want to pass the announcement by specifying the date and participant in the subject title and remove it when the time comes. I want to use the filter feature instead of selecting the participants one by one.

**1.4 Ranks 1st in budget and permit approvals**

As HR (Corporate Authority), I want to initiate the process when the budget allocation or days off/vacation is required and approval is received from HM

**1.5 Change personal and title information on their profile**

As HR (Corporate Authority), I want to enter and change personal and title information on my own page.

**1.6 Can chat**

As HR (Corporate Authority), I want to start a new chat and chat with employees or I want to enter the existing chat area and continue the conversation.


**2)Head Manager**

**2.1 Has Access to Reporting**

As HM, I want to be able to access a report of the days off, expenses, ToDo's used by the employees and download it via pdf/excel.

**2.2 Ranks 2nd in budget and permit approvals**

As HM, I want to approve the budget or days off/vacation request from PM and forward it to HR (Corporate Authority)

**2.3 Announcement Assigns, Displays**

As HM , I want to pass the announcement by specifying the date and participant in the subject title and remove it when the time comes. I want to use the filter feature instead of selecting the participants one by one.

**2.4 Change Personal Information on Their Profile**

As HM, I want to change  personal  information on my own page.

**2.5 Can Chat**

As HM, I want to start a new chat and chat with employees or I want to enter the existing chat area and continue the conversation.


**3)Project Manager**

**3.1 Creates software teams**

As PM, I want to create my own software team and I want to use filtering features instead of searching through all users one by one.

**3.2 Task assigns**

As PM want to assign tasks to my team , I want to specify the title subject and select users by filtering.

**3.3 Announcement assigns, displays**

As PM , I want to pass the announcement by specifying the date and participant in the subject title and remove it when the time comes. I want to use the filter feature instead of selecting the participants one by one.

**3.4 Can track ToDo's of employees**

As a PM, I want to have a template where I can follow the progress of the tasks assigned to the members of my team in ToDo; I want to see the project topic, members and duedate.

**3.5 Ranks 3rd in budget and permit approvals**

As PM, I want to be the first person to be forwarded when they create a budget or days off/vacation request from my team, and I want this to be forwarded to HM in case of approval.

**3.6 Has access to reporting**

As PM, I want to be able to access a report of the days off, expenses, ToDo's used by the employees and download it via pdf/excel.

**3.7 Can change personal information on their profile**

As PM (Corporate Authority), I want to change  personal  information on my own page.

**3.8 Can chat**

As PM, I want to start a new chat and chat with employees or I want to enter the existing chat area and continue the conversation.


**4)Team Leader**

**4.1 Task assigns**

I want to assign tasks to my team as TL, I want to specify the title subject and select users by filtering.

**4.2 Announcement assigns, displays**

As TL , I want to pass the announcement by specifying the date and participant in the subject title and remove it when the time comes. I want to use the filter feature instead of selecting the participants one by one.

**4.3 Can track ToDo's of employees**

As a TL, I want to have a template where I can follow the progress of the tasks assigned to the members of my team in ToDo; I want to see the project topic, members and duedate.

**4.4 Has access to reporting**

As a TL, I want to be able to access a report of the days off, expenses, ToDo's used by the employees and download it via pdf/excel.

**4.5 Change personal information on their profiles**

As a TL , I want to change  personal  information on my own page.

**4.6 Budget or DayOff Demand**
as a TL I want to create a budget request or days off/vacation for work 

**4.7 Can chat**

As a TL I want to start a new chat and chat with employees or I want to enter the existing chat area and continue the conversation.


**5)Senior| Junior | Intern**

**5.1 View and Sets ToDo progress**

As a Senior| Junior |Intern, I want to be able to view the tasks assaigned to me on my ToDo page, view my team if any and show my progression on task.

**5.2 Displays announcements**

As a Senior| Junior| Intern, ı want to display announcements 

**5.3 Change personal information on their profile**

As a Senior| Junior |Intern, I want to change  personal  information on my own page.

**5.4 Budget Demand**

As a Senior| Junior |Intern,I want to create a budget request or days off/vacation for work 

**5.5 Can chat**

As a Senior| Junior |Intern ,I want to start a new chat and chat with employees or I want to enter the existing chat area and continue the conversation.


### User Scenerios

**1)Human Resources( Corporate Authority)**

**1.1 Purchases the application**
* Goes to the platform page
* Comes to the purchasing screen, clicks on the BUY button
* Company information login page (company and card information)
* After the purchase is completed, a verification link is sent to the email address and confirmation is obtained by clicking on the link
* Registers, (created with the company Id kept locally)
* Login becomes

**1.2 Makes and edits Employee entries**

* Login
* Go to Employee page, click on create button
* Personal information is opened and filled and saved
* Title information is entered and saved, an e-mail is sent to the employee for the registration process

**1.3 Announcement assigns, displays**
* Login becomes
* Goes to the announcement page
* Select date from calendar, forwarded to Announcements table
* Select member from Employees table and save it, it is forwarded to Announcements table
* Enter Topic, Subject in the Announcements table and save with Member and DateTime

**1.4 Ranks 1st in budget and days off/vacation approvals**
* Login
* Goes to Request page
* Check Budget Request or Days off/Vacation table 
* Confirm according to HM's response

**1.5 Change personal information and title information on their profile**
* Login
* Goes to My profile page
* Switches to the Personal Information or Title Information page
* Edite clicks 
* Implement changes
* Save

**1.6 Can chat**
* Login 
* Chat page opens
* Click on start new chat, select a user or click on an existing chat


**2)Head Manager**
**2.1 Has access to reporting**
* Login
* Opens the report page
* ToDo notifications, Announcement, Title Profile appears
* Click on the pdf and excel download buttons here

**2.2 Ranks 2nd in budget and permit approvals**
* Login
* Goes to Request page
* Check Budget Request or Days off/Vacation table 
* Confirm according to PM's response

**2.3 Announcement assigns, displays**
* Login becomes
* Goes to the announcement page
* Select date from calendar, forwarded to Announcements table
* Select member from Employees table and save it, it is forwarded to Announcements table
* Enter Topic, Subject in the Announcements table and save with Member and DateTime

**2.4 Change personal information on their profile**
* Login
* Goes to My profile page
* Switches to the Personal Information page
* Edite clicks 
* Implement changes
* Save

**2.5 Can chat**
* Login 
* Chat page opens
* Click on start new chat, select a user or click on an existing chat

**3)Project Manager**

**3.1 Creates software teams**
* Login
* Goes to Employee page
* Selects member using filtering from Teams table (Department | Position| Team | ID) 
* Clicks the Add button and the added users appear in the Members table
* Team name is written
* Save

**3.2 Task assigns**
* Login
* Goes to the ToDo page
* Selects member using filtering from the Employees table (Department | Position| Team | ID) 
* Click the Add button and the added users appear in the Members table
* Task is written
* Save

**3.3 Announcement assigns, displays**
* Login becomes
* Goes to the announcement page
* Select date from calendar, forwarded to Announcements table
* Select member from Employees table and save it, it is forwarded to Announcements table
* Enter Topic, Subject in the Announcements table and save with Member and DateTime

**3.4 Can track ToDo's of employees**
* Login
* Goes to ToDo page
* Progress bar shows task assigned, contacts, progress and duedate

**3.5 Ranks 3rd in budget and permit approvals**
* Login
* Goes to Request page
* Check Budget Request or Days off/Vacation table 
* Make a decision

**3.6 Has access to reporting**
* Login
* Opens the report page
* ToDo notifications, Announcement, Title Profile appears
* Click on the pdf and excel download buttons here

**3.7 Can change personal information on their profile**
* Login
* Goes to My profile page
* Switches to the Personal Information page
* Edite clicks 
* Implement changes
* Save

**3.8 Can chat**
* Login 
* Chat page opens
* Click on start new chat, select a user or click on an existing chat

**4)Team Leader**

**4.1 Task assigns**
* Login
* Goes to the ToDo page
* Selects member using filtering from the Employees table (Department | Position| Team | ID) 
* Click the Add button and the added users appear in the Members table
* Task is written
* Saved

4.2 Announcement assigns, displays
* Login 
* Goes to the announcement page
* Select date from calendar, forwarded to Announcements table
* Select member from Employees table and save it, it is forwarded to Announcements table
* Enter Topic, Subject in the Announcements table and save with Member and DateTime

**4.3 Can track ToDo's of employees**
* Login
* Goes to ToDo page
* Progress bar shows task assigned, contacts, progress and duedate

**4.4 Has access to reporting**
* Login
* Opens the report page
* ToDo notifications, Announcement, Title Profile appears
* Click on the pdf and excel download buttons here

**4.5 Change personal information on their profiles**
* Login
* Goes to My profile page
* Switches to the Personal Information page
* Edite clicks 
* Implement changes
* Save

**4.6 Budget and DayOff Demand**
* Login
* Go to request page select Budget or DayOff | Vacation 
* Enter explanation and date than create

**4.7 Can chat**
* Login 
* Chat page opens
* Click on start new chat, select a user or click on an existing chat

**5)Senior| Junior | Intern**
**5.1 Sets ToDo progress**
* Login 
* Comes to the ToDo page
* Enters sprints and finish dates in the template
* Changes progress according to your progress
* Save

**5.2 Displays announcements**
* Login
* Goes to the announcement page
* Displays Topic Subject from template

**5.3 Change personal information on their profile**
* Login
* Goes to My profile page
* Switches to the Personal Information page
* Edite clicks 
* Implement changes
* Save

**5.4  Budget and DayOff Demand**
* Login
* Go to request page select Budget or DayOff | Vacation 
* Enter explanation and date than create

**5.5 Can chat**
* Login 
* Chat page opens
* Click on start new chat, select a user or click on an existing chat

### DrawIo






![UserScenerioHR drawio](https://github.com/CrnTarim/HrPlatform/assets/105538551/f5258d8d-b208-4a79-9ee1-42d708e9f052)

### Lastly
You can access the original document written here :https://app.clickup.com/9003221462/v/dc/8ca4gep-400/8ca4gep-160





