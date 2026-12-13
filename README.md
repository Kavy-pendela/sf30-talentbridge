# TalentBridge – Salesforce 30-Day Challenge

## Day 1/30 – Meet Your Client

### Tasks Completed
- Created a Salesforce Developer Edition Org.
- Explored the Salesforce Sales application.
- Checked Organization Edition.
- Configured India Standard Time (Asia/Kolkata).
- Created two client Accounts:
  - Nimbus Software
  - Orbit Fintech
- Explored Salesforce Data Storage Usage.

### What I Learned
Salesforce Accounts represent companies or organizations. In the TalentBridge recruitment project, Accounts represent client companies that hire candidates through the agency.

### Bonus Learning
Learned how to check Data Storage and File Storage usage in Salesforce Setup.

### Next
Day 2 – Continue building the TalentBridge recruitment solution.
### DAY-1 Ended.



## Day 2/30 – Job Openings

### Objective
Create a custom Salesforce object to manage job openings received from TalentBridge clients.

### Tasks Completed
- Created custom object: Job Opening (`Job_Opening__c`).
- Created Client lookup relationship with Account (`Client__c`).
- Created Status picklist with Open, On Hold and Closed values.
- Set Open as the default Status.
- Created Min Experience number field (`Min_Experience__c`).
- Created three Job Opening records.

### Job Records

### Job Records Created

| Job Title | Client | Status | Min Experience |
|---|---|---|---|
| Salesforce Developer | Nimbus Software | Open | 2 years |
| QA Engineer | Orbit Fintech | Open | 1 year |
| Java Lead | Nimbus Software | Closed | 6 years |

### List View
- Created Open Jobs list view.
- Filter: Status equals Open.
- Columns: Job Title, Client, Min Experience.

### What I Learned
Custom objects help businesses manage information that standard Salesforce objects do not cover.

**Label vs API Name:** A Label is the user-friendly field name displayed on the screen, whereas an API Name is the technical name used in Salesforce configuration and code.

Example:
- Label: Min Experience
- API Name: `Min_Experience__c`

### Day 2 Outcome
Learned how to create custom objects, lookup relationships, picklist fields, number fields, records and list views.

### Next
Day 3 – Continuing the TalentBridge Salesforce project.

#PermiesIntelliSF30 #Salesforce #SalesforceDeveloper
