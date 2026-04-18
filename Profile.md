Definition: Profile is a collection of permission and settings that determines what user will be able to do and what user will be able to see. You can create 1000 new custom profiles into system <br> 

Things you can control using Profile:<br>
- Administrative Permissions<br>
- Custom App Settings (Visible | Default)<br>
- Field-Level Security (Read Access | Edit Access) <br>
- General User Permissions<br>
- Login Hours<br>
- Login IP Ranges<br>
- Page Layouts<br>
- Password Policies<br>
- Record Type Settings<br>
- Session Settings<br>
- Standard Object Permissions (Read | Create | Edit | Delete | View All | Modify All)<br>
- Custom Object Permissions (Read | Create | Edit | Delete | View All | Modify All)<br>
- Tab Settings (Tab Hidden | Default Off | Default On)

You can assign standard object and custom object permissions on profile

<img width="924" height="152" alt="image" src="https://github.com/user-attachments/assets/d656c2d7-3a19-40d1-8b6f-b765e849733f" />

<br>
Best practices of profile:
- Adopt the principle of least privilege.<br>
- Minimize the number of profiles in system.
- User permission sets to open up access for users.
- Give description and proper naming conventions.
- Secure profiles with Login IP ranges and Login Hours.
- Regularly audit profiles and clean up unused profiles to improve performance.
- Do not clone standard profile unnecessarily. 
- Leverage enhanced profile view by enabling it under user management settings.

Important points about profile:<br>
- Single user only assigned to single profile but a single profile can be assigned to multiple users<br>
- You can not customize anything in standard profile<br>
- Every profile should have atleast one visible app<br>
- View all and Modify all option in object level security is not available for ideas, pricebooks, article types and products

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/fbc60b72-49d2-4b64-af72-5460e2c6eb54)

You can change the profile view to Enhanced view by going to -> User Management Settings --> Enhanced Profile User Interface
