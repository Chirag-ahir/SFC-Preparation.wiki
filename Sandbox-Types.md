What is Metadata?<br>
Metadata is the salesforce configuration data such as Fields, Page Layouts, Profiles and Flow.

What is Data Storage?<br>
Space consumed by records such as Accounts and Contacts.

What is file storage?<br>
Space consumed by documents, images or PDF Files.

What is Sandbox Template?<br>
Sandbox templates allow you to pick specific objects and data to copy to your Full or Partial Copy sandbox to control the size and content of each sandbox

Data vs MetaData: <br>

--> When you refresh your sandbox:<br>
* Copies data into sandbox<br>
* Copies MetaData into sandbox<br>

--> When you make changes in sandbox<br>
* Push MetaData to production<br>
* Does not put data to production<br>

If you create an account with name ABC in a sandbox, it will not push to Production<br>
If you change a contact's email address in a sandbox, it will not push to Production<br>
Addiding, Deleting, Editing records in sandbox, does not change records in other environments. Because it's not good practice to change any live data.

## What is Sandbox?<br>
A sandbox in Salesforce is a copy of your production environment that you can use for various purposes such as development, testing, and training without affecting the actual production data and applications. Sandboxes are isolated from your production environment, ensuring that any changes you make do not impact your live environment.

## Salesforce provides several types of sandboxes, each serving different needs:<br>

Developer Sandbox: This is a basic sandbox with a limited amount of storage. It's intended for individual use, mainly for development and testing purposes.
* Available in Professional Edition<br>
* Refresh interval is 1 time in 1 day<br>
* Storage capacity is 200 MB
* No data from production
* Designed for development activity for the individual developer


Developer Pro Sandbox: Similar to the Developer Sandbox but with more storage, allowing for larger data sets to be used during development and testing. 
* Available in Unlimited & Performance Edition
* Refresh interval is 1 time in 1 day
* Storage capacity is 1 GB
* No data from production
* Designed for development activity for the group of developers

Partial Copy Sandbox: This sandbox includes a subset of your production data, providing a more realistic environment for testing and training. It includes templates to select specific objects and data. 
* Available in Enterprise, Unlimited & Performance Edition
* Refresh interval is 1 time in 5 days
* Storage capacity is 5 GB
* Sample data from production (10K Records per object)
* Designed for UAT Testing

Full Sandbox: This is a complete replica of your production environment, including all data and metadata. It is used for performance testing, load testing, and staging before deployment to production. Full Sandboxes can be refreshed every 29 days. 
* Available in Unlimited & Performance Edition
* Refresh interval is 1 time in 29 days
* Storage capacity is same as prod
* Sample data exact same as prod
* Designed for staging environment

## Sandbox you tube videos:
Sandbox Types: https://youtu.be/EynmGq7Q7mc?si=nU7V4jjcWgN7kKXB<br>
Create a sandbox: https://youtu.be/DzBc5SA1kyw?si=cgs34lJGuwr_YaH0<br>
Create connection b/w sandbox & Prod: https://youtu.be/vJm3rsFts8U?si=Sj2FniM9TTa33t-k<br>
Migrate changes from sandbox to prod using changeset: https://youtu.be/x7tMnA8lzjk?si=GwNR9Wd0OcgBxMxU<br>
Change Set Playlist: https://www.youtube.com/watch?v=c4wGOMIYfEo&list=PLFNbZmUNjID5Wej5SE0ronnj5m61cJjS2 

Number of sandbox per edition:<br>

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/f5a5c93a-773e-427d-a21f-119c185c2b87)

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/86535657-c10b-4b73-9bd5-a18bd8544ca8)

![image](https://github.com/Chirag-ahir/SFC-Preparation/assets/72852725/b49480be-3c48-44bd-984a-3bbdc1bd96b4)

![image](https://github.com/user-attachments/assets/2f655816-3a42-4252-bcca-c7e65c6e8aa5)



