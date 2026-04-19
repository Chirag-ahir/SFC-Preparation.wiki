Omni-Channel is a powerful customer service feature that helps route various types of work items (like cases, leads, chats, and tasks) to the most suitable, available agents in real time. It enables organizations to manage and balance their agents' workload efficiently by automatically distributing these items based on predefined routing rules and agent capacity.


Step 1: Enable Omni-Channel.

![image](https://github.com/user-attachments/assets/654ac166-b5b2-452b-822d-c3f2b1c2e242)

Step 2: Create a new service channel.

![image](https://github.com/user-attachments/assets/5948b923-0a0d-4a99-9927-f906b254f4e1)

Step 3: Create routing configurations.<br>
There are three types of routing available<br>
* Queue based routing
* Skill based routing
* External routing

![image](https://github.com/user-attachments/assets/89d2a67f-ca5f-4515-9fdb-4b2855aae8a9)

Step 4: Assign routing configurations to queues while creating new Queue.

![image](https://github.com/user-attachments/assets/bd32f2e5-7475-4c33-b490-e9cec428bb1d)

Step 5: Create presence configurations. Here you can Specify capacity of agent and other settings.

![image](https://github.com/user-attachments/assets/cc56e244-36bc-443e-99f1-f3ba98575774)

Step 6: Create presence statuses. Here you can create a new status for your agents and assign it to existing channel.

![image](https://github.com/user-attachments/assets/a92e3259-f3c6-4d84-b2d0-53de67edbfd6)

Step 7: Add presence statuses to profiles. Go to service user profile edit page and make status available for them.

![image](https://github.com/user-attachments/assets/df53a62e-18fc-41f6-8f07-7d4f40ea906b)

![image](https://github.com/user-attachments/assets/53140018-d182-4749-a346-aba281910d7d)

Step 8: Add the Omni-Channel box to the user interface (UI). Go to lightning app manager and edit service console, Add omni channel in utility items. You can add omni supervisor in a similar way to Navigation Items

![image](https://github.com/user-attachments/assets/f16ec295-3ce4-4449-9531-5da2cf7b6be5)

If you don't want to do manual work, you can configure omnichannel using Service Setup also. 

![image](https://github.com/user-attachments/assets/833f843b-1e50-4fc7-b814-0f38677fac0a)
 

## Grant access of omni supervisor tab to system admin and supervisors only

Go to service agent profile and make the tab visibility as default off of Omni Supervisor Tab

![image](https://github.com/user-attachments/assets/759932f5-da02-4800-b12d-285a184b83dd)

What is agent capacity?<br>
Agent Capacity refers to the amount of "work" a agent can handle at any given time.

Work Item Size – Work Item Size defines how much weight each item consumes from Agent capacity 
Suppose Agent Capacity is 20 and Work Item Size is 5, then agent can handle 4 Work Item.

Routing Model – Routing Model used to distribute work to agents and it determines which available agent receives a new work item first. There are two models Least Active and Most Active.

Least Active – Work is routed to the agent who has the lowest total number of open work items.

Most Active – Work is routed to the agent who has greatest  difference between their total work capacity and capacity they are currently using.


https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/service_presence_administrators.pdf
