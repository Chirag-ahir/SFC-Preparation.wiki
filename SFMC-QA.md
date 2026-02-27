SFMC Playlist: https://www.youtube.com/watch?v=GgjB1856y6M&list=PLb9ia6Q-jyuX8N_RmPpO1lgVODSyASUKk### ### 

What is Role?<br>
Role is a defined collection of permissions that determines what actions a user can perform and what data they can access within the platform.

What is Business Units?<br>
Business Units are distinct or separate workspaces within a single enterprise account that allows different departments, brands, or regions to manage their own data, content, and user access.

What is IP Warming?<br>
IP Warming is the process of gradually increasing email volume from a new dedicated IP address over 4-6 weeks to establish a positive sender reputation

What is the Difference between Subscriber and Contact?<br>
Subscriber is a person who opted in to receive marketing communication from you company (email level identity) while contact is a broad, cross-channel profile representing any individual in your system.

What is Subscriber Key and Contact Key?<br>
Subscriber Key is a unique key used to identify someone in email studio while contact key is used in Contact Builder and used to identify someone across different channels. 

What is the difference between Is Testable and Is Sendable?<br>
Is Testable allows a DE to be used within the Preview and Test function for QA, allowing users to preview emails without needing to send while Is Sendable Used for production sends within actual marketing campaigns.

What is the difference between Commercial Email and Transactional Email?<br>
Commercial email are type of emails sent by a company to its leads or customers for marketing and promotion purposes such as new offers, discounts while Transactional emails are triggered by user actions such as password resets, order confirmations and must be strictly functional.

What is Test Send Thresholds?<br>
A Test Send Threshold is a safety control that gives you warning when a test email exceeds a specific number of recipients.

What is Sender Profile?<br>
Sender Profile is a reusable configuration that defines the "From" Name and "From" Email address for email sends.

What is Delivery Profile?<br>
Delivery Profile is a reusable component of a Send Classification that defines technical delivery settings, specifically the IP address, footer content, and header settings for an email send.

What is Soft Bounce?<br>
Soft Bounce is a temporary email delivery failure caused by issues like a full mailbox, server downtime, or large message size.

What is Hard Bounce?<br>
Hard Bounce indicates a permanent email delivery failure, usually due to an invalid, non-existent, or blocked email address.

What is Technical Bounce?<br>
Technical Bounce is a type of soft bounce caused by temporary, infrastructure-related issues rather than an invalid email address.

What is Blocked Bounce?<br>
Blocked Bounce occurs when an email server rejects a message due to security, reputation, or content filtering issues.

What is List unsubscribe?<br>
If recipient unsubscribe any specific category from list than it will consider as list unsubscribe, example unsubscribing from news letter.

What is Master unsubscribe?<br>
Master unsubscribe is a comprehensive opt-out action that removes a subscriber from all marketing communications across your entire organization.

What is Global unsubscribe?<br>
Global unsubscribe is a platform-level opt-out where a user unsubscribes from all emails sent from any account within the entire Salesforce Marketing Cloud ecosystem.

What is All Subscriber List?<br>
All Subscriber List the master list that acts as the database of record for all subscribers, storing their unique key, email address, and global subscription status.

What is the difference between Exclusion list and Suppression list?<br>
Exclusion lists are temporary, campaign-specific filters used to prevent specific subscribers from receiving a single, current email send while Suppression list are permanent "do not contact" lists applied globally to prevent subscribers from receiving any future emails, mostly used for compliance.

What is Auto Suppression?<br>
Auto Suppression is an automated safety feature that prevents specific email addresses or domains from receiving messages, acting as a "do-not-contact" list applied automatically across sends.

What is Profile Management?<br>
Profile Management is the process of creating, organizing, and managing subscriber attributes such as name, birthdate and preferences to enable personalized, targeted communication.

What is Preference Management?<br>
Preference Management is a feature allowing subscribers to control the type, frequency, and channel (email, SMS, push) of communications they receive using a dedicated portal.

What is Standard DE?<br>
Standard Data Extension is a user-defined, flexible table designed to store and manage custom sets of subscriber or relational data.

What is Filtered DE?<br>
A Filtered Data Extension is a no-code segmentation tool used to create a subset of data from a single source Data Extension based on specific criteria.

What is Random DE?<br>
A Random Data Extension is a feature to randomly split a source data extension into smaller, separate, and sendable data extensions.

What are different types of Retention Policy?<br>
- Individual Record
- All records and data extensions
- All records

What are different categories of Data Extension?<br>
- Normal DE - Data Extension created for dedicated Business Units
- Shared DE - Data Extension that can be used among different Business Units
- Synchronized DE - Data Extension which data comes from Salesforce


What is the difference between creating DE from Email Studio and Creating DE from Contact Builder?<br>

When you create DE from Email studio: 
1. You can create three different types of DE (Standard, Filtered, Random)
2. Only way to add records is to import CSV file
3. You can search for a record in DE
4. You can add multiple fields at once
5. Primary Key and Nullable is available
6. You will have ability to clone existing DE

When you create DE from Contact builder: 
1. You don't have ability to create Filtered and Random DE
2. You can add Individual record and CSV Import
3. You can not search for a record in DE
4. You can edit existing record
5. Primary Key and Required is available
6. You will not have ability to clone existing DE


What is Send Throttling?<br>
Send throttling is a feature that restricts the speed and volume of email or mobile pushes, spreading large sends over a defined daily timeframe.

What is List Detective?<br>
List Detective is a built-in, automated data hygiene tool that scans email addresses during import and before sending to identify and exclude invalid and inactive email addresses.

What are three different types of splits in Journey Builder?<br>
- Decision Split: Creates different paths based on specific criteria or attributes.
- Engagement Split: Evaluates if a contact opened an email, clicked a link, or if an email bounced, creating "Yes" or "No" paths based on interaction.
- Random Split: Divides contacts randomly into up to 10 different paths, ideal for A/B testing or split testing different content.

What is Contact Evaluation?<br>
Contact Evaluation determines which records from entry source enter a journey based on whether you choose to evaluate "All Records", "Only new records" or "New and re-entering records".

What is Exit Criteria?<br>
Exit Criteria is a configuration setting that automatically removes contacts from a journey when they meet specific conditions, such as making a purchase or generating revenue, It basically help in preventing unnecessary communication.

What is Goal?<br>
Goal is a measurable objective defined for a specific campaign, allowing marketers to evaluate performance, track ROI, and automatically measure how many contacts reach the desired milestone.