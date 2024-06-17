Flows are powerful tools for automating business processes, collecting data, and guiding users through various tasks. Flows support a wide range of operations to manipulate data and execute actions. Some of the key operations supported in Flows include:<br>

<b>Record Creation</b>: Flows can create new records in Salesforce objects like Leads, Contacts, Accounts, Opportunities, etc.

<b>Record Updates</b>: Flows can update existing records in Salesforce objects, allowing you to modify field values based on certain criteria.

<b>Record Deletion</b>: Flows can delete records from Salesforce objects, though this operation should be used with caution due to its irreversible nature.

<b>Record Lookup</b>: Flows can retrieve records from Salesforce objects based on specified criteria, allowing you to work with existing data.

<b>Screen Elements</b>: Flows can display screens to users, collecting input through various elements like text fields, picklists, checkboxes, etc.

<b>Conditional Logic</b>: Flows support conditional logic, allowing you to make decisions based on the values of variables, user input, or other criteria.

<b>Subflows</b>: Flows can call other flows (subflows), allowing you to modularize your processes and reuse common functionality.

<b>Apex Actions</b>: Flows can call Apex code to perform complex calculations or execute custom business logic.

<b>Email Alerts</b>: Flows can trigger email alerts to notify users or stakeholders about specific events or conditions.

<b>Approval Processes</b>: Flows can initiate approval processes, allowing you to automate the approval/rejection of records based on predefined criteria.

<b>Database Operations</b>: Flows can perform various database operations like querying records, inserting records, updating records, etc.

What is mean by bulkify a flow?<br>
To bulkify a Flow means to design and optimize it to efficiently handle and process multiple records at once without hitting Salesforce's governor limits.

We have six different types of flows in salesforce. 

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/a9863152-7805-4bd6-bb7f-c7cc223cf19e)

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/82be4d8a-cbce-427c-98a1-af9e43c71063)

STEP1: Select a object in which you want to create a flow. <br>

STEP2: Set the entry criteria: (When to trigger a flow) <br>

STEP3: Set Entry Conditions 

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/96f05588-f6d7-4b4e-abd7-3af73c17b6dd)


Flows are able to create, edit, and delete records in Salesforce, send emails, show relevant data and gather input from users, and generate outbound messages

## Screen Flow:
Screen Flows are a type of Flow in Salesforce that allows you to create guided, interactive processes for your users. Screen Flows are used to collect data from users through a series of screens. They can be triggered manually by users, embedded on record pages, or accessed through Lightning pages, apps, or components. Screen Flows are particularly useful for creating complex forms, multi-step wizards, or any interactive user process.

Ex. you can create a user-friendly Screen Flow that simplifies the case creation process for support agents, ensuring that all necessary information is collected and recorded accurately. 

## Record-Triggered Flow:
Record-Triggered Flows in Salesforce are automated processes that are initiated when a record is created, updated, or deleted. These flows allow you to automate complex business processes without needing to write Apex code. They are part of Salesforce Flow, a powerful tool for implementing business logic.

Ex. we can create a record-triggered flow to post closed case details to Chatter group whenever a Case's stage is changed to Closed.

Simplified Steps:
1. Create a new Record-Triggered Flow for Case.
* Set the trigger to A record is updated.
* Add a condition: Stage equals Closed.
* Choose to run the flow Only when a record is updated to meet the condition requirements.
2. Add Chatter Action:
* Add a new Action element.
* Select Post to Chatter.
* Configure the post with:
* Post To: This Record's Chatter Feed
* Message: "The Case {![Case].CaseNumber} has been closed. Please check for further details."
* Save and Activate:

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/e966ff63-2676-41e3-9479-6182c900e6f7)

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/4b92c006-e463-464b-98b0-a9df6c1ea596)

## Schedule-Triggered Flow

A Schedule-Triggered Flow in Salesforce is a type of flow that runs automatically at specified intervals. It is a powerful automation tool within Salesforce that allows users to schedule certain actions to occur at specific times without manual intervention. This can be particularly useful for tasks that need to be repeated regularly or actions that should be taken at a set time.

Ex. we can create a schedule-triggered flow which ensures that opportunities that have been kept in the "Negotiation" stage for more than 30 days are automatically updated to "Closed - Lost," helping sales teams keep their pipeline data current and actionable. This schedule triggered flow will run everyday at 12:00 AM

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/29e02be2-290b-42d1-b7fe-d4446392e61c)

