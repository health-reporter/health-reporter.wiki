# Definitions 

**System**

By „system“ we mean our Windows desktop application.

**User**

By „user“ we mean a health professional who uses our application.

**Preset**

A „preset“ is a group of predefined tests that users can choose for a new client.

# Requirements

## Requirements related to clients
  
1. A user shall be able to add new clients to the system. [Use case](https://github.com/BA5S85/health-reporter/wiki/_Adding-new-clients-to-the-system)
2. A user shall be able to update client information (first and last name, group name, email, gender, date of birth). [Use case](https://github.com/BA5S85/health-reporter/wiki/_Updating-Client-information)
3. A user shall be able to delete clients from the system. [Use case](https://github.com/BA5S85/health-reporter/wiki/_Deleting-clients)
4. A user shall be able to view their clients on "[Clients Main Table](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-1---clients-main-table-view)" view.  
5. A user shall be able to search clients by first name, last name, group name on "[Clients Main Table](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-1---clients-main-table-view)" view. [Use case](https://github.com/BA5S85/health-reporter/wiki/_Searching-clients)  
6. A user should see the total number of clients on "[Clients Main Table](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-1---clients-main-table-view)" view.   
7. A user should see the clients firstName, lastName, groupName, Last Apprisal and Age on "[Clients Main Table](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-1---clients-main-table-view)" view.  
8. A user should see clients complete [appraisal history](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-4---clients-appraisal-history-view) if he/she clicks on clients name (or row) on "[Clients Main Table](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-1---clients-main-table-view)" view.  

## Requirements related to appraisals
  
9. A user shall be able to see client’s full name, age, gender and group name on ["Clients Appraisal History"](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-4---clients-appraisal-history-view) view.
10. A user shall be able to add new appraisals of the selected client to the [client’s appraisal history](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-4---clients-appraisal-history-view).
11. A user shall be able to add new tests into the system from ["Clients Appraisal History"](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-4---clients-appraisal-history-view) view.
12. A user shall be able to see user test scores of each test (results are sorted by dates – last date scores are in the beginning of table) on the ["Clients Appraisal History"](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-4---clients-appraisal-history-view) view.
13. A user shall be able to see for each test in which units the measurement/observation was taken on the ["Clients Appraisal History"](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-4---clients-appraisal-history-view) view.
14. A user should see the overall ratings for health categories (in percents) on the ["Clients Appraisal History"](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-4---clients-appraisal-history-view) view.
15. A user after selecting an [appraisal history](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-4---clients-appraisal-history-view) of some client and clicking on test user should see the rating scale where different colors represent different rating levels (with explanation of color meanings and scores that separate one level from the next).
16. A user after selecting an [appraisal history](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-4---clients-appraisal-history-view) of some client and clicking on test user should see the test score in a scale next to the rating scale (black line).
17. A user after selecting an [appraisal history](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-4---clients-appraisal-history-view) of some client and clicking on test user should see which age group formula was used to calculate test score and/or rating scale.
18. A user after selecting an [appraisal history](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-4---clients-appraisal-history-view) of some client and clicking on test user should see test notes (if available).
19. A user shall be able to go back to the clients' table by clicking the 'Clients' button on the ["Clients Appraisal History"](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-4---clients-appraisal-history-view) view.
  
## Requirements related to tests
  
20. A user should see the total number of tests. ([See tests view](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-5---tests-main-view))
21. A user must be able to add new tests to the system. ([See tests view](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-5---tests-main-view))    
22. A user shall be able to update tests (all fields except ID field). ([See tests view](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-5---tests-main-view))  
23. A user shall be able to delete tests. ([See tests view](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-5---tests-main-view)) 
24. A user shall be able to view their tests. ([See tests view](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-5---tests-main-view))
25. A user shall be able to search tests by name. ([See tests view](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-5---tests-main-view))
26. A user shall be able to enter formulas to compute additional health indicators. ([See tests view](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-5---tests-main-view)) 
27. A user shall be able to see all the tests that belog under the category that user has clicked on. ([See tests view](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-5---tests-main-view)) 

## Requirements related to presets

28. A user shall be able to add presets to the system.
29. A user shall be able to add new tests to the preset (update).
30. A user shall be able to delete presets.
31. A user shall be able to view presets.

## Requirements related to the whole system

1. The system's interface must be in English.
2. The colors used should be neutral and conservative.
3. The system must support keyboard and mouse.
4. The system automatically calculates health indicators if user enters formula.  
5. The system should ask confirmation before the delete action.
6. The system should keep records of dates and user names if they are updated.