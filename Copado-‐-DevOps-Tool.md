Webinar: https://youtu.be/X4zCw40Lmg0?si=be7VQqZ-sy5T7xNL

What is Copado?<br>
Copado is a complete end-to-end DevOps solution for Salesforce that provides simple configurations and a point-and-click UI. It's build on top of Salesforce and available as a managed package.

What are current challenges of change sets?
- No Rollbacks
- Merge Conflicts
- Manual Overhead
- Lack Of Version Control
- Sandbox Synchronization
- No Automated Deployment
- No Auditing/Reporting


What is Copado?<br>
Copado is an end-to-end, low-code DevOps platform to manage the Software delivery lifecycle for Salesforce and other SaaS Applications. It provides you with a complete system to plan, track, and carry out your DevOps activities.

What is SFDX?<br>
SFDX is the set of tools and features provided by Salesforce to improve the development experience of their platform.

What is DevOps?<br>
DevOps is a combination of practices that automate and enable greater effectiveness in building and running software. It combines the technical practices of Continuous Delivery with the business practices of lean management and lean product development.

What is Metadata pipelines?<br>
Metadata Pipelines are a feature in Copado that allows you to define a unidirectional flow for migrating changes in Salesforce metadata from one environment to another. The primary purpose for metadata pipeline is to create a structured path for metadata changes through different environments. Each environment in the pipeline represents a stage in the deployment process.

What is source format pipelines?<br>
Source Format Pipelines is a feature in Copado that allows you to transition from Copado CI/CD for Salesforce to a new modular architecture. With Source Format Pipelines, you can perform tasks such as committing changes, promoting them, and deploying them in a more efficient and user-friendly manner. 

What is Copado Pipeline?<br>
A pipeline is a simple, graphical representation of the path that changes will follow through the release process.

What is Static Code Analysis?<br>
Static Code Analysis is a type of quality check that allows you to analyze your code to find inefficiencies and detect common errors in the code. 

What is Value Stream Maps?
Value stream maps enables you to visualize your entire team as a flow and easily identify bottlenecks in your DevOps process.

What is Copado Compliance Hub?<br>
Copado Compliance Hub, that allows you to scan all the metadata changes made in your environments in order to spot and identify security breaches.

What is a pull request?<br>
A pull request is an approval process before merging two branches so that the changes are introduced in a controlled way. 

What is Version Control System?<br>
Version Control System is a tool that tracks changes to files over time, allowing developers to revert to previous versions, collaborate effectively, and manage different versions of code or other project files.

What is a Git repository?<br>
The repository is the container where the branches, files and commits are stored.  

- Feature Branch: It is generated from the release branch. This is the branch where developers apply the modifications related to the features. Once a developer is done with the changes, the feature branches are merged into the release branch.

- Release Branch: It is branched off from master and groups the features branches' changes you have been working on. After all the developers have integrated their contributions in the release branch, the release branch is merged and deployed into the master branch. 

<img width="1138" height="518" alt="image" src="https://github.com/user-attachments/assets/b65c0ff1-b5c7-48bf-a11f-a19ba9d68206" />

What is User Story?<br>
A user story is the smallest unit of work in an Agile framework. User Stories establish a direct relationship between a change and its functional equirement.

What is Commit?<br>
A commit is a process used in Copado to link changes to a user story and record these changes in a Git repository.

What is Promote?<br>
Promote is a process to move or deploy user stories or changes from one environment to another following a designated pipeline.

What is Promotion?<br>
A promotion is a container used to deploy one or multiple user stories from one environment to another following a designated pipeline. Promotions can go from left to right (forward) in your pipeline. 

What is the Promotion Branch?<br>
A promotion branch is a copy of the destination environment branch where all the related user stories feature branches are merged prior to the deployment to Salesforce. 

What is Release?<br>
A release is a feature that allows you to group user stories to promote them together as well as to keep track of the version of changes that your application experiences after every deployment.

What is Source Environment?<br>
A Salesforce organization or instance of an application that carries all your changes to be promoted to the next environment. 

What is Destination Environment?<br>
Destination Environment is a Salesforce organization or instance of an application that keeps and reflects your final changes.

What is Destination Branch?<br>
A destination branch is a copy of the content included in the destination environment.

What is Back Promotion?<br>
A Back Promotion is a process that allows you to promote user stories from higher environments back to lower environments. There are two ways to create a back promotion. You can create back promotion from:<br>

1. The Pipeline page <br>
2. A Promotion record.

What is the difference between “Back Promote” and “Back Promote & Deploy” in Copado?<br>
Back Promote creates a promotion record, while Back Promote & Deploy automatically deploys the user stories.

Dave and the team have promoted their changes from Dev1 to INT environment. The team now wants to back promote their changes to the Dev2 environment. From the pipeline manager, the team select **Back Promote** button. Now, what is the next step for them?<br>
They will now have to manually launch the Deployment from the promotion record using the Merge & Deploy changes button.

What is Copado CLI?<br>
The Copado CLI is a Salesforce CLI plugin that provides users a one-stop shop from where they can execute Copado-related tasks and leverage Git and Salesforce commands. 

What is the difference between "Ready to Promote" and "Promote & Deploy"?<br>
- "Ready to Promote" indicates a user story is prepared for a promotion, indicating it's ready to be moved to the next environment in the pipeline, Selecting this checkbox makes your user story available in Pipeline Manager.
- "Promote and Deploy", on the other hand, is a feature that combines the creation of a promotion and the subsequent deployment of that promotion to the target environment. 


List down the steps of the deployment process using Copado?<br>
- Saved changes in the Dev Org must be included as metadata in a user story record.
- After the user story record is add with the required components, Copado will perform the GIT operation automatically creating a feature branch in the GIT repository for each user story. where only the components committed to the user story will be included.
- Create a promotion and pick the user stories to deploy. Copado will execute the XML package and merge the changes with the destination branch in GIT.

What is an org credential?<br>
A connection between a specific user and one Salesforce environment.

What is Project?<br>
A project is a container of your user stories.

Which functionality does copado offer to allow users to save custom conflict resolution strategies for conflicts similar to those solved manually in the past?<br>
Copado Intelligent Deployment

What are the different statuses of promotion's execution?<br>
- Completed.
- Completed with Errors.
- Merge Conflict.
- Validated.
- Validation Failed.

What is Deployment tasks?<br>
Deployment tasks in Source Format Pipelines are a way to automate and manage specific actions or processes that need to be performed during a deployment.

What are the different "Type" of deployment steps?<br>
- Manual Task
- Apex Task
- Salesforce Flow
- Data Template - Salesforce
- CuNostom Settings Deployment Task
- Function

What are two conflict resolution types COpado provides?<br>
- Automatic - Auto Resolve
- Automatic - Semantic Merge

What is order grouping?<br>
It organizes your Quote lines into different groups based on specific criteria such as product categories, order types, or customer segments. 

What is connection behaviour?<br>
A connection behavior is a template used to define the promotion, back-promotion behaviors, and automations and quality gates that will be applied throughout your DevOps process.

What are available Apex test levels in Salesforce?<br>
- NoTestRun
- RunSpecifiedTests
- RunLocalTests
- RunAllTestsInOrg

What is metadata item in copado?<br>
A metadata item is a representation of a Salesforce metadata type. A metadata group is simply a collection of metadata items. 

What is a pipeline manager?<br>
Pipeline Manager is a dedicated user interface (a Salesforce Lightning page/tab) in Copado that provides a visual, centralized workspace for monitoring and managing your pipelines.

