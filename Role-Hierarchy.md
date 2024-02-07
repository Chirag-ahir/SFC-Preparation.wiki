A role hierarchy works together with sharing settings to determine the levels of access users have to your Salesforce data. Users can access the data of all the users directly below them in the hierarchy.

Role hierarchy automatically grants record access to users above the record owner in the hierarchy. By default, the Grant Access Using Hierarchies option is enabled for all objects. It can only be changed for custom objects.

To control sharing access using hierarchies for any custom object, enter Sharing Settings in the Quick Find box and select Sharing Settings. In the Organization Wide Defaults section, click Edit. **Deselect Grant Access Using Hierarchies** if you want to prevent users from gaining automatic access to data owned by or shared with their subordinates in the hierarchies.

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/6e15295d-1571-4648-a5f1-0cf924120b05)

You can disable Role hierarchy checkbox only for custom object, for standard object Role hierarchy enable by default. You can not disable Role hierarchy for standard objects. 


To access role hierarchy go to -> Setup -> Search for Roles <br>
To create a new role in role hierarchy tap on Add Role in Role Hierarchy

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/31c5ec58-9011-4f50-99c9-af31ff7844a5)

Revoke access of object shared with role hierarchy: https://youtu.be/Za3HvlSuTCs?si=n3pK9kgKBUjD6FwT&t=1353 

