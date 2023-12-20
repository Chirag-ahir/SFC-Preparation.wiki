- Field level security is a part of data level security model in salesforce which controls whether a user can see and edit the value for a particular field on an object's record. 
- We can control field level security in Profile and Permission sets.
- You can define field-level security either of these ways.
1. For multiple fields on a single permission set or profile.
2. For a single field on all profiles (By using field accessibility)

<b>Method 1:</b><br>

STEP1: Go to particular object field for which you want to set field level security

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/d7e6b3c6-9795-4af5-80e1-ac97589d9d60)

STEP2: Click for Set Field-Level Security

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/c8505483-23ca-4283-a08b-aa84e20f6ea1)

STEP3: Here you can set Visible and Read-Only permission according to different profiles

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/74f6b4d9-bc38-4128-81ae-539f3f1ec0b3)

<b>Method 2:</b><br>


<b><u>Consideration and Best practice for sharing rules</u></b>
- You can not edit field visibility for standard objects and standard fields


<b><u>QA:</u></b><br>
What is the difference between Visible and Read Only?<br>
"Visible" means Read and Update permission; and "Read Only" removes the Edit facet. If you enable only visible check box, then user can read & edit that field.