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
### DAY-2 Ended


## Day 3/30 – Candidates and Applications

### Objective
Build a Candidate and Application management system using Salesforce and establish a many-to-many relationship between Candidates and Job Openings.

### Tasks Completed
- Created Candidate custom object (`Candidate__c`).
- Added Email, Phone and Total Experience fields.
- Created Application custom object (`Application__c`).
- Configured Application Number using Auto Number (`APP-{0000}`).
- Created Master-Detail relationships with Candidate and Job Opening.
- Added Stage picklist with Applied, Screening, Interview, Offered, Hired and Rejected.
- Created Applicant Count Roll-Up Summary field on Job Opening.

### Sample Records
| Candidate | Experience | Applied Job |
|---|---:|---|
| Priya Sharma | 3 years | Salesforce Developer |
| Arjun Reddy | 1.5 years | QA Engineer |
| Sneha Rao | 0 years | QA Engineer |

### Applicant Count Verification
- Salesforce Developer: 1 applicant.
- QA Engineer: 2 applicants.

### What I Learned
- A junction object connects two objects in a many-to-many relationship.
- Master-Detail relationships establish parent-child relationships.
- Auto Number generates unique record numbers automatically.
- Roll-Up Summary fields calculate information from related child records.

### Bonus Learning
A standard Roll-Up Summary field cannot be created on Account to count Job Openings because the Account–Job Opening relationship is Lookup, not Master-Detail.

### Day 3 Outcome
Created a Candidate and Application management structure and configured an automatic applicant count for each Job Opening.

### Next
Day 4 – Continue building the TalentBridge recruitment solution.
### DAY-3 Ended


## Day 4/30 – Rules That Protect the Data

### Objective
Protect TalentBridge data using Salesforce Validation Rules and Cross-Object Formula fields.

### Tasks Completed

**1. No Negative Experience**
- Created validation rule: `Experience_Not_Negative`.
- Formula: `Total_Experience__c < 0`.
- Error message: Experience cannot be negative.

**2. No Applications for Closed Jobs**
- Created validation rule: `Job_Must_Be_Open`.
- Used `ISNEW()` and `ISPICKVAL()` to check the related Job Opening status.
- Prevents new applications for closed jobs.

**3. Meets Experience**
- Created Formula field: `Meets_Experience__c`.
- Return type: Checkbox.
- Formula: `Candidate__r.Total_Experience__c >= Job_Opening__r.Min_Experience__c`.

### What I Learned
- Validation Rules prevent incorrect data from being saved.
- Cross-Object Formulas access fields from related objects.
- `ISNEW()` checks whether a record is newly created.
- `ISPICKVAL()` checks a picklist value.

### Bonus Learning
ISNEW() ensures the closed-job validation rule blocks new applications but allows existing applications to be updated.

### Day 4 Outcome
Configured validation rules and a cross-object formula to protect recruitment data and check candidate experience against job requirements.

### Next
Day 5 – Continue building TalentBridge.
###DAY-4 Ended.


## Day 5/30 – Recruiters and Hiring Managers

### Objective
Configure user access and permissions in Salesforce for Hiring Managers and Recruiters.

### Tasks Completed

1. Created a Hiring Manager user with a Standard User profile.
2. Configured Field-Level Security for the Application Stage field.
3. Made the Stage field Read-Only for the Hiring Manager.
4. Created a permission set named `TB Hiring Manager`.
5. Granted Read access to Job Opening, Candidate, and Application objects.
6. Assigned the TB Hiring Manager permission set to the Hiring Manager user.
7. Created another permission set named `TB Recruiter`.
8. Granted Read, Create, and Edit permissions on Job Opening, Candidate, and Application objects.
9. Granted Edit Access to the Application Stage field.
10. Tested the different access levels by logging in as the Hiring Manager.
11. Removed the TB Recruiter permission set after testing.

### What I Learned

- Profiles provide the baseline permissions for users.
- Field-Level Security controls whether users can view or edit specific fields.
- Permission Sets provide additional permissions to users.
- Administrators can assign multiple permission sets to the same user.
- Different users can have different levels of access based on their job responsibilities.

### Bonus Learning

Companies prefer Permission Sets because they can grant additional permissions to different users without creating and maintaining many separate profiles.

### Key Salesforce Concepts

- User Management
- Profiles
- Permission Sets
- Field-Level Security (FLS)
- Object Permissions
- User Access Management

### Day 5 Outcome

Practiced configuring user access in Salesforce by creating Hiring Manager and Recruiter permission sets and testing their different access levels.

### Next

Day 6 – Continue building the TalentBridge recruitment management application.
###DAY-5 Ended


## Day 6/30 – Interview Reminder Flow

### Objective
Automate interview scheduling reminders using a Salesforce Record-Triggered Flow.

### Work Completed
- Created a Record-Triggered Flow on the Application object.
- Set up the flow to identify Applications entering the Interview stage.
- Added a Create Records element to create a Task.
- Created a Formula Resource named `Interview_Due_Date`.
- Used the formula `TODAY() + 2` to calculate the due date.
- Configured the flow structure with Start, Create Records, and End elements.

### What I Learned
- Record-Triggered Flows automate actions when records are created or updated.
- Create Records elements can automatically create Salesforce records.
- `$Record.Id` refers to the record that triggered the flow.
- Formula Resources help calculate dates dynamically.
- Entry conditions control when a flow runs.

### Challenge Faced
I faced an issue while updating Priya Sharma's Application to the Interview stage. I am working on resolving the issue and verifying the automatic Task creation.

### Next Steps
- Verify the Task creation.
- Confirm the Task priority, assigned user, and due date.

- Test that duplicate Tasks are not created.
- Complete the flow testing.

### Day 6 Outcome
Built the initial structure of an Interview Reminder Flow for the TalentBridge recruitment application.

###DAY-6 Ended


## Day 7/30 – Import Day: Your First Apex

### Objective
Import multiple Candidate records using Apex and create related Applications.

### Tasks Completed
- Enabled and opened Salesforce Developer Console.
- Executed Apex code using Execute Anonymous.
- Tested normal DML insert and observed the validation error.
- Used `Database.insert(people, false)` for partial success.
- Successfully inserted Rahul Verma and Anita Das.
- Kiran Kumar was rejected because his experience was negative.
- Added Kiran manually with the corrected experience of 1 year.
- Created Applications for the three new candidates.
- Verified the Salesforce Developer Applicant Count.

### What I Learned
- Apex is Salesforce's programming language.
- Normal DML insert uses all-or-none behavior.
- Database.insert with `false` allows partial success.
- SaveResult helps identify successful and failed records.
- Validation Rules protect Salesforce data quality.

### Incident Note
The initial candidate import failed because Kiran Kumar had negative experience, violating the Candidate validation rule. The normal insert operation rolled back all three records. I changed the code to use partial success with `Database.insert(people, false)`, which saved Rahul and Anita while rejecting Kiran. After correcting Kiran's experience to 1 year, I added him manually and created his Application.

### Day 7 Outcome
Successfully practiced Apex data insertion, partial save handling, validation errors, and creating related Application records.

### DAY-7 Ended

## Day 8/30 – Candidate Duplicate Checker Using Apex

### Client Problem
Recruiters were creating duplicate candidate records, sometimes using email addresses with different capitalization. This caused confusion and repeated communication with candidates.

### Objective
Build a reusable Apex class to group candidates by email and identify duplicate email addresses.

### What I Built
- Created a temporary duplicate candidate named `Priya S`.
- Used Priya Sharma's email address in capital letters for testing.
- Created a reusable Apex class named `CandidateDuplicates`.
- Implemented the `byEmail()` method to group candidates by email.
- Implemented the `duplicateEmails()` method to identify duplicate email addresses.
- Executed the class using Execute Anonymous in Salesforce Developer Console.
- Verified the duplicate email in the Debug Log.
- Deleted the temporary duplicate candidate after testing.

### Apex Concepts Learned
- Apex Classes and Static Methods
- Lists, Maps, and Sets
- String methods: `toLowerCase()` and `trim()`
- SOQL queries
- Duplicate identification using Map collections
- Debugging with `System.debug()`

### Problem Faced and Solution
The same candidate email was stored with different capitalization. A direct comparison could treat these as different values.

I used `trim().toLowerCase()` to normalize email addresses before grouping them. This helped identify duplicate emails regardless of capitalization or surrounding spaces.

### Bonus Learning
- `toLowerCase()` converts email addresses to lowercase for consistent comparison.
- `trim()` removes leading and trailing spaces.
- `Set<String>` stores unique email addresses and avoids repeated duplicate values.

### Testing and Verification
- Apex class execution completed successfully.
- Debug Log displayed the duplicate email:

  `priya@example.com`

- Temporary candidate `Priya S` was deleted.
- Original candidate `Priya Sharma` was retained.

### Day 8 Outcome
Successfully created and tested a reusable Apex class to identify duplicate candidate email addresses using Lists, Maps, Sets, and String methods.

### Next
Day 9 – Continue building the TalentBridge Salesforce application.
###DAY-8 Ended


## Day 9/30 – SOQL Reporting

### Objective
Used SOQL (Salesforce Object Query Language) to retrieve and analyze TalentBridge recruitment data.

### Tasks Completed

- Queried open Job Openings with zero applicants.
- Retrieved Applications in the Interview stage, including Candidate, Job Opening, and Client details.
- Used a parent-to-child relationship query to retrieve Job Openings and their related Applications.
- Used SOQL aggregate functions with `GROUP BY` to count Applications by Stage.
- Used a bind variable to find Candidates with at least 2 years of experience.

### Query Results

- Open jobs with zero applicants: 0 records.
- Applications in Interview stage: 0 records.
- Parent-to-child query: 3 Job Opening records returned.
- Application counts: Applied – 4; blank Stage – 2.
- Bind-variable query executed successfully and returned matching Candidate records.

### What I Learned

- SOQL retrieves records from Salesforce objects.
- `__r` is used to access related records through relationship queries.
- Parent-to-child queries use child relationship names.
- `GROUP BY` and `COUNT()` help summarize records.
- Bind variables make queries safer and easier to maintain.

### Bonus Learning

Bind variables separate query values from query logic and help prevent SOQL injection.

### Day 9 Outcome

Practiced SOQL relationship queries, aggregate queries, and bind variables to generate useful recruitment reports.

### Next
Day 10 – Continue building the TalentBridge Salesforce application.

### DAY-9 Ended.

## Day 10/30 – The Client Sends the Sheet Again

### Objective
Practised Apex DML operations to manage candidate records and prevent duplicate records using Email as an External ID.

### Tasks
- Configured the Candidate Email field as an External ID.
- Used `Database.upsert()` to insert new candidates and update existing candidates.
- Updated QA Engineer applications from Applied to Screening using Apex.
- Practised deleting a candidate using `delete`.
- Restored a deleted candidate using `undelete` and `ALL ROWS`.

### Upsert Results
- Rahul Verma – Existing candidate updated with 2.5 years of experience.
- Meena Iyer – New candidate created with 5 years of experience.

### What I Learned
- Upsert combines insert and update operations.
- External IDs help Salesforce identify matching records.
- `update` modifies existing records.
- `delete` moves records to the Recycle Bin.
- `undelete` restores deleted records.
- `ALL ROWS` helps retrieve deleted records.

### Day 10 Outcome
Practised Apex DML operations for managing candidate and application records.

### Next
Day 11 – Continue building the TalentBridge Salesforce application.

### DAY-10 Ended.

## Day 11 – Hitting the Limits | Apex Bulkification

**Topics Learned:**
- Salesforce Governor Limits
- SOQL 101 error
- Apex Bulkification
- Relationship Queries
- Set and Map Collections

**What I Built:**
1. Created a Bulk Test Job.
2. Inserted 150 Candidate records.
3. Inserted 150 Application records.
4. Fixed non-bulkified Apex code using relationship queries.
5. Practiced an alternative solution using Set and Map.

**Problem Faced:**

The previous developer's code executed SOQL queries inside a loop, resulting in the error:

`System.LimitException: Too many SOQL queries: 101`

**Solution:**

Used a relationship query to retrieve Candidate experience in a single SOQL query. Also implemented Set and Map to retrieve and access Candidate records efficiently.

**Biggest Learning:**

Always avoid SOQL queries and DML statements inside loops. Write bulkified Apex code to handle multiple records efficiently.

**Status:** Completed

#PermiesIntelliSF30 #Salesforce #Apex #Bulkification

### DAY-11 Ended.

## Day 12 – Your First Trigger

### What I learned
Today I learned how Apex Triggers and Handler Classes work in Salesforce.

### What I built
- Created an Apex Handler Class: `ApplicationTriggerHandler`.
- Created an Apex Trigger: `ApplicationTrigger` on `Application__c`.
- Prevented candidates from applying multiple times for the same job.
- Automatically closed a Job Opening when an application Stage changed to Hired.

### Testing
- Tried creating a duplicate application for Arjun Reddy on QA Engineer. Salesforce blocked it with the expected error message.
- Changed Priya Sharma's Salesforce Developer application Stage to Hired.
- Verified that Salesforce Developer Job Opening Status changed to Closed.

### Bonus Challenge
1. Handler classes keep trigger code clean, reusable, and maintainable.
2. `oldMap` helps identify changes between the old and new record values.

### Key Learning
Apex Triggers automate business processes, while Handler Classes keep the logic organized.

**Next:** Day 13
### DAY-12 Ended.

## Day 13 – Prove It Works: Test Classes

**What I completed:**
- Created `ApplicationTriggerTest` using `@IsTest` and `@TestSetup`.
- Tested duplicate Application prevention.
- Tested automatic Job Opening closure when a candidate is hired.
- Tested bulk processing with 200 Application records.
- Successfully passed all 3 test methods with 0 failures.

**Problem faced:** Initially, all three tests failed during test data setup. I added clearer error handling to identify the insertion issue and corrected the test class.

**Key Learning:** Apex test classes verify trigger behaviour, help identify errors, and ensure bulk operations work correctly.

**Result:** 3 tests passed, 0 failures.
### DAY-13 Ended.

## Day 14 – Apex Bulkification: Hiring Incident

### Incident
Updating 150 applications to Hired caused the Salesforce error: `Too many SOQL queries: 101`.

### Root Cause
The teammate placed SOQL queries and DML updates inside a loop, exceeding Salesforce governor limits.

### Fix
Restored the bulkified `closeFilledJobs()` method. It collects application and job IDs, performs SOQL outside loops, and updates jobs in one DML operation.

### Regression Test
Added `hiring150AtOnceClosesTheJob()` to test hiring 150 applications in one transaction.

### Result
- Apex tests: 4 passed, 0 failed.
- Final bulk update: 150 applications successfully updated.
- Governor-limit error resolved.
### DAY-14 Ended.

## Day 15 – Each Client Sees Only Its Own Jobs

### Objective
Configure record-level security so the Hiring Manager can access only Nimbus Software's Job Openings and cannot access Orbit Fintech's jobs.

### What I Built
- Configured Job Opening Organization-Wide Defaults (OWD) to Private.
- Created a custom Apex Sharing Reason: Hiring Manager.
- Added a Hiring Manager lookup field to the Account object.
- Assigned the Hiring Manager to Nimbus Software and left Orbit Fintech unassigned.
- Created the `JobSharing` Apex class to share Job Opening records programmatically.

### Testing Results
- Salesforce Developer – Nimbus Software: Read access granted.
- Java Lead – Nimbus Software: Read access granted.
- QA Engineer – Orbit Fintech: No access.
- Bulk Test Job – Orbit Fintech: No access.
- Verified access using `UserRecordAccess`.
- Verified the Hiring Manager's Job Openings list.

### Problem Faced and Solution
Initially, the Hiring Manager could not access the Nimbus Software Job Openings. I checked the user assignment, Account lookup, Apex sharing logic, and record-level access. I corrected the Hiring Manager assignment and reran the sharing class.

The final access test confirmed that Nimbus jobs were visible and Orbit jobs remained inaccessible.

### Key Learning
Apex Managed Sharing allows developers to grant record-level access dynamically using custom sharing reasons while maintaining a private sharing model.

### Next
Day 16 – Continuing my Salesforce learning journey.

#PermiesIntelliSF30
### DAY-15 Ended.

## Day 16 — When Things Go Wrong

### What I built
- Created a custom Error Log object (`Error_Log__c`) with Auto Number, Source, Severity, and Message fields.
- Created three Apex classes: `ApplicationException`, `Logger`, and `StageService`.
- Implemented stage validation and exception handling.
- Used a Logger class to store DML exception details in Error Log records.

### Testing
- Tested an invalid stage (`Interviewing`) and confirmed the expected `ApplicationException` message.
- Tested a failed update using a deleted Load Test Application.
- Confirmed the method returned `0`.
- Verified Error Log records were created (`LOG-001` and `LOG-002`).

### Problem faced and solution
The failed update initially needed a safe way to test exception handling. I used a deleted Load Test Application record to trigger a DML exception and verified that the Logger stored the error details.

### Key learning
Learned how to handle exceptions, log technical errors, and show clear error messages without exposing technical details to users.

### Next
Day 17 — Continuing my Salesforce learning journey.

#PermiesIntelliSF30
### DAY-17 Ended

## Day 17 — Settings the Client Can Change

### What I Built
- Created the `Recruiting_Setting__mdt` Custom Metadata Type.
- Added `Max_Active_Applications__c` and `Stale_After_Days__c` fields.
- Created the Default configuration record.
- Built the `RecruitingSettings` Apex class to read settings safely.
- Added `limitActiveApplications()` to `ApplicationTriggerHandler`.
- Updated `ApplicationTrigger` to enforce the active application limit before insert.

### Testing
- Set Max Active Applications to 1.
- Tested Arjun Reddy's application for Admin Consultant while he already had an active QA Engineer application.
- Salesforce correctly blocked the second application with the error:
  `This candidate already has 1 active applications (limit 1).`

### Problem Faced and Solution
Initially, the limit was 3 because the Default Custom Metadata record was missing, so the Apex fallback value was used. I created the Default record and set the limit to 1. The validation then worked correctly.

### Key Learning
Custom Metadata allows business settings to be changed without modifying Apex code.

### Bonus Learning
Custom Metadata records can be deployed with the application, making configuration easier to move between environments compared with hard-coded constants.

**Next:** Day 18 — Salesforce 30-Day Challenge.

### DAY-17 Ended.


## Day 18 — Work in the Background

### What I Built
- Created a Profile Score field on the Candidate object.
- Developed the `CandidateScoringJob` Apex class using the Queueable interface.
- Calculated candidate scores based on email, phone, experience, and applications.
- Created `CandidateTrigger` to automatically enqueue the scoring job after a new candidate is inserted.

### Testing
- Executed the Queueable job manually using `System.enqueueJob()`.
- Verified the job status as Completed in Apex Jobs.
- Checked candidate Profile Scores, including 75 and 100.
- Implemented automatic scoring for newly created candidates.

### Problem Faced and Solution
Initially, Salesforce displayed `Variable does not exist: Profile_Score__c` because the Profile Score field had not been created. I created the Number field with the correct API name and successfully executed the Queueable job.

### Key Learning
Queueable Apex allows time-consuming processing to run asynchronously in the background, improving the user experience.

### Bonus Learning
The trigger runs after insert to avoid repeatedly enqueueing the scoring job when the job itself updates the candidate's Profile Score.

**Next:** Day 19 — Salesforce 30-Day Challenge.
### DAY-18 Ended.

## Day 19 — Batch Apex and Scheduled Apex

### What I Built
- Created an `Is_Stale__c` checkbox field on the Application object.
- Developed the `StaleApplicationBatch` Apex class implementing `Database.Batchable<SObject>` and `Schedulable`.
- Used Batch Apex to identify inactive applications based on the `Stale_After_Days__c` Custom Metadata setting.
- Updated stale applications by checking the Is Stale checkbox.
- Scheduled the batch to run every night at 2 AM using a cron expression.

### Testing and Verification
- Set Stale After Days to 0 for testing.
- Executed the batch using `Database.executeBatch()`.
- Verified that the Apex Job completed successfully.
- Confirmed that active applications were marked as stale and Hired applications were excluded.
- Restored Stale After Days to 14.
- Scheduled the nightly job and verified its state as Waiting.

### Problem Faced and Solution
- Initially, I was unsure how to verify whether the batch updated the records.
- Used SOQL and Developer Console debug logs to check the Is Stale values.
- Confirmed that the batch updated the expected applications.

### Bonus Challenge
- Understood the cron expression `0 0 2 * * ?` for running a job every day at 2 AM.
- Learned the weekday 7 AM expression: `0 0 7 ? * MON-FRI`.

### Key Learning
Learned how Batch Apex processes large volumes of records and how Scheduled Apex automates recurring background jobs.

### Next Step
Day 20 — Talking to Other Systems.
### DAY-19 Ended.


## Day 20 – Talking to Other Systems (Apex HTTP Callout)

### What I learned and built
- Created Candidate fields for PIN Code, City, and State.
- Configured Remote Site Settings to allow access to the India Postal PIN Code API.
- Created the `PinCodeService` Apex class to make an HTTP GET callout.
- Retrieved City and State details using an Indian PIN code.
- Created `PinCodeServiceTest` using `HttpCalloutMock` to test API responses without making a real internet call.
- Tested both successful responses and unknown PIN-code exception handling.

### Testing
- Tested PIN code `500081`.
- Expected City: Hyderabad.
- Expected State: Telangana.
- Both test scenarios produced the expected results.

### Problem faced and solution
I needed to test an external API without depending on an actual internet connection during Apex tests. I solved this by implementing `HttpCalloutMock` and creating mock responses for successful and empty PostOffice results.

### Key learning
Learned how Apex HTTP callouts integrate Salesforce with external REST APIs and how mock callouts make testing reliable.

### Next
Day 21 – Continuing the Salesforce 30-Day Challenge.
### DAY-21 Ended.

## Day 21 – Break-Fix Lab: The Job That Never Ran

**Objective:** Identify and fix silent Batch Apex failures.

### What I worked on
- Reproduced a batch failure by clearing the Stale After Days Custom Metadata field.
- Investigated the failure using Salesforce Apex Jobs.
- Updated RecruitingSettings with null-safe fallback values.
- Learned to monitor batch jobs and log failures using AsyncApexJob and Error_Log__c.

### Problem faced
The batch failed with `Attempt to de-reference a null object` because the Stale After Days configuration was empty.

### Solution
Added fallback values in RecruitingSettings:
- Max Active Applications: 3
- Stale After Days: 14

### Key Learning
Reliable Salesforce automation requires proper configuration handling, error logging, and job monitoring.

**Status:** Day 21 completed.
