Using role hierarchy information is visible only to its owners and users above them in the role hierarchy. Create sharing rules for other users who also require access. Sharing rule is a third level in record level security. Sharing rules helps us to open up access for records with Roles, Roles and Sub-ordinates and Public groups.<br>
* You can give two types of access using sharing rules: **Read Only or Read/Write**<br>
When you want to share a bunch of records between two Public groups or Roles then sharing rules comes into picture. <br>


Sharing rules are of two types:
- Based on record owner
- Based on criteria
- Guest user access, based on criteria

Shae record to another role using Sharing rule (Based on record owner):<br>
https://youtu.be/OphMKt86TMY?si=Gl9gVbzi1GzCwiWs&t=2021 


To access sharing rules for any object:-
- STEP1: Go to Sharing Settings from quick find
- STEP2: Select a object on which you want to create sharing rules

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/201cd4fa-8372-4a8d-9c4e-7ba81c3d96d1)

- STEP3: Click new under sharing rules

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/b8dd44a5-f7a0-4a4c-816b-b6b23df12d86)

- STEP4: Fill out required details as per your requirements

![image](https://github.com/user-attachments/assets/3577d1d2-ac7c-4bae-a5cd-9c580101c8ad)

<b><u>Consideration and Best practice for sharing rules</u></b>

- You can define up to 300 sharing rules for each object including 50 criteria based sharing rules<br>
- You can't include high-volume portal users in sharing rules because they don't have roles, and can't be in public group<br>
- When you delete sharing rule, the sharing access created by that rule will automatically deleted<br>

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/61c274ec-272e-4d59-abba-e056c25c163a)

<b><u>QA:</u></b><br>
Which objects cannot have sharing rules?<br>
Objects controlled by parent

We can share records with Public Groups, Roles, Roles and Subordinates, Portal Roles, Portal Roles and Subordinates

![image](https://github.com/user-attachments/assets/23276e8a-1dbf-4c74-9f0a-0d00093ff7dc)
 