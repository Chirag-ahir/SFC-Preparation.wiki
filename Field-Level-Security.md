Field level security is a third part of data level security model in salesforce which controls whether a user can see and edit the value for a particular field on an object's record. 
- We can control field level security in Profile and Permission sets.
- You can define field-level security either of these ways.
1. For multiple fields on a single permission set or profile.(By going to particular profile or permission set)
2. For a single field on all profiles (By going to particular field)


<img width="1052" height="480" alt="image" src="https://github.com/user-attachments/assets/55255877-7add-42ed-9b66-17799c7baf6d" />


<b>Method 1: By going to particular field</b><br>

STEP1: Go to particular object field for which you want to set field level security

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/d7e6b3c6-9795-4af5-80e1-ac97589d9d60)

STEP2: Click for Set Field-Level Security

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/c8505483-23ca-4283-a08b-aa84e20f6ea1)

STEP3: Here you can set Visible and Read-Only permission according to different profiles

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/74f6b4d9-bc38-4128-81ae-539f3f1ec0b3)

<b>Method 2: By going to particular profile or permission set</b><br>

Method 2.1 (By using Profile)

STEP1: Go to particular profile on which you want to restrict field access<br>
STEP2: Scroll down to the field accessibility section 

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/da4419dc-d8cd-4b86-a9b0-d91d2c68a3c0)

STEP3: Select any standard or custom object for which you want to modify field level access and click on View

STEP4: Here you can modify Read access and Edit access for all the fields on that object for selected profile 

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/1df4ad55-c8a3-405a-8f23-953c953c0394)


Method 2.2 - (By using Permission set)

STEP1: Select any particular permission set on which you want to modify field level security and go to object settings

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/ef3e30a5-5601-4217-bf7f-091d0be877e9)

STEP2: Select the object on which you want to modify field level security 

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/424084f1-e948-43b3-9d40-941f5529c814)

STEP3: Here you can modify Field Permissions by specifying Read Access and Edit Access for different fields on that object

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/c78e4299-580d-41c2-9d5d-8410e04e06a2)


You can control field properties from page layout <br>

<img width="1114" height="483" alt="image" src="https://github.com/user-attachments/assets/fd00cd82-fc82-4467-875a-5a6d81f86b43" />


You can control field properties from Lightning Record Page<br>

<img width="1036" height="426" alt="image" src="https://github.com/user-attachments/assets/6d65c134-41f8-4189-8ca8-dde27c0bf81c" />


<b><u>Consideration and Best practice for sharing rules</u></b>
- You can not edit field level access for any standard fields
- Field accessibility is a one place where you can modify all the field at once for all different profile.

<b><u>QA:</u></b><br>
What is the difference between Visible and Read Only?<br>
"Visible" means Read and Update permission; and "Read Only" removes the Edit facet. If you enable only visible check box, then user can read & edit that field.