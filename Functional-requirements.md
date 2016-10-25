# Definitions 

**System**

By „system“ we mean our Windows desktop application.

**User**

By „user“ we mean a health professional who uses our application.

**Preset**

A „preset“ is a group of predefined tests that users can choose for a new client.

# Requirements

## Requirements related to clients

[Clients table view mockup](https://github.com/BA5S85/health-reporter/wiki/Mockups#clients-table-view)
  
1. A user shall be able to add new clients to the system. [[use case](https://github.com/BA5S85/health-reporter/wiki/_Adding-new-clients-to-the-system)] [[issue](https://github.com/BA5S85/health-reporter/issues/15)]
2. A user shall be able to update client information (first and last name, group name, email, gender, date of birth). [[use case](https://github.com/BA5S85/health-reporter/wiki/_Updating-Client-information)] [[issue](https://github.com/BA5S85/health-reporter/issues/27)]  
3. A user shall be able to delete clients from the system. [[use case](https://github.com/BA5S85/health-reporter/wiki/_Deleting-clients)] [[issue](https://github.com/BA5S85/health-reporter/issues/28)]
4. A user shall be able to search clients by first name, last name, group name on Clients table view. [[use case](https://github.com/BA5S85/health-reporter/wiki/_Searching-clients)] [[issue](https://github.com/BA5S85/health-reporter/issues/29)]
5. A user should see the total number of clients on Clients table view. [[use case]( https://github.com/health-reporter/health-reporter/wiki/_Showing-total-number-of-clients)] [[issue](https://github.com/BA5S85/health-reporter/issues/17)]
6. A user should see all his/her clients information - first name, last name, group name, last appraisal and age on Clients table view. [[use case]( https://github.com/health-reporter/health-reporter/wiki/_Seeing-clients-information)] [[issue](https://github.com/BA5S85/health-reporter/issues/16)]
7. A user should see clients complete appraisal history if he/she clicks on clients name (or row) on Clients table view. [[use case](https://github.com/health-reporter/health-reporter/wiki/_Seeing-clients-appraisal-history)] [[issue](https://github.com/BA5S85/health-reporter/issues/46)] 

## Requirements related to appraisals

[Clients appraisal history view mockup](https://github.com/BA5S85/health-reporter/wiki/Mockups#clients-appraisal-history-view)
  
9. A user shall be able to see client’s full name, age, gender and group name on Clients appraisal history view. [[use case](https://github.com/health-reporter/health-reporter/wiki/_Viewing-client%E2%80%99s-full-name,-age,-gender-and-group-name-on-appraisal-history-view)] [[issue](https://github.com/BA5S85/health-reporter/issues/19)]
10. A user shall be able to add new appraisals of the selected client to the Clients appraisal history view. [[use case](https://github.com/health-reporter/health-reporter/wiki/_Adding-new-appraisals-of-the-selected-client)] [[issue](https://github.com/health-reporter/health-reporter/issues/48)]
11. A user shall be able to add tests to the selected appraisals. [[use case](https://github.com/health-reporter/health-reporter/wiki/_Adding-tests-to-appraisals)] [[issue](https://github.com/BA5S85/health-reporter/issues/24)]
12. A user shall be able to see client's test scores of each test (results are sorted by dates – last date scores are in the beginning of table) on the Clients appraisal history view. [[use case](https://github.com/health-reporter/health-reporter/wiki/_Seeing-client's-test-scores)] [[issue](https://github.com/health-reporter/health-reporter/issues/44)]
13. A user shall be able to see for each test in which units the measurement/observation was taken on the Clients appraisal history view. [[use case](https://github.com/health-reporter/health-reporter/wiki/_Seeing-units-of-the-measurements-in-appraisals)] [[issue](https://github.com/health-reporter/health-reporter/issues/45)]
14. A user should see the overall ratings for health categories (in percents) on the Clients appraisal history view. [[use case](https://github.com/health-reporter/health-reporter/wiki/_Seeing-the-overall-ratings-for-health-categories)] [[issue](https://github.com/health-reporter/health-reporter/issues/60)]
15. A user after selecting an appraisal history of some client and clicking on test should see the rating scale where different colors represent different rating levels (with explanation of color meanings and scores that separate one level from the next). [[use case](https://github.com/health-reporter/health-reporter/wiki/_Seeing-rating-scale-when-selecting-an-appraisal-in-appraisal-history-view)] [[issue](https://github.com/health-reporter/health-reporter/issues/61)]
16. A user after selecting an appraisal history of some client and clicking on appraisal should see the test score in a scale next to the rating scale (the bold black line). [[use case](https://github.com/health-reporter/health-reporter/wiki/_Seeing-a-test-score)] [[issue](https://github.com/health-reporter/health-reporter/issues/62)]
17. A user after selecting an appraisal history of some client and clicking on appraisal should see which age group formula was used to calculate test score and/or rating scale. [[use case](https://github.com/health-reporter/health-reporter/wiki/_Seeing-age-group)] [[issue](https://github.com/health-reporter/health-reporter/issues/63)]
18. A user after selecting an appraisal history of some client and clicking on test should see appraisal notes (if available). [[use case](https://github.com/health-reporter/health-reporter/wiki/_Seeing-appraisal-notes)] [[issue](https://github.com/health-reporter/health-reporter/issues/64)]
19. A user shall be able to go back to the clients' table by clicking the 'Clients' button on the Clients appraisal history view. [[use case](https://github.com/health-reporter/health-reporter/wiki/_Going-back-to-the-clients'-view)] [[issue](https://github.com/BA5S85/health-reporter/issues/20)]
20. A user shall be able to add tests of a selected appraisal to a preset. [[issue](https://github.com/health-reporter/health-reporter/issues/71)]
  
## Requirements related to tests

[Tests view mockup](https://github.com/BA5S85/health-reporter/wiki/Mockups#tests-view)
  
20. A user should see the total number of tests. [[use case] (https://github.com/health-reporter/health-reporter/wiki/_Showing-total-number-of-tests)] [[issue](https://github.com/BA5S85/health-reporter/issues/25)]
21. A user must be able to add new tests to the system. [[use case](https://github.com/health-reporter/health-reporter/wiki/_Adding-new-tests-to-the-system)] [[issue](https://github.com/BA5S85/health-reporter/issues/23)]
22. A user shall be able to update tests (all fields except ID field). [[use case](https://github.com/health-reporter/health-reporter/wiki/_Updating-Tests)] [[issue](https://github.com/BA5S85/health-reporter/issues/49)]
23. A user shall be able to delete tests. [[use case](https://github.com/health-reporter/health-reporter/wiki/_Deleting-tests)] [[issue](https://github.com/BA5S85/health-reporter/issues/50)]
24. A user shall be able to view their tests. [[use case](https://github.com/health-reporter/health-reporter/wiki/_Seeing-inserted-tests)] [[issue](https://github.com/BA5S85/health-reporter/issues/26)]
25. A user shall be able to search tests by name. [[use case](https://github.com/health-reporter/health-reporter/wiki/_Searching-tests)] [[issue](https://github.com/health-reporter/health-reporter/issues/65)]
26. A user shall be able to enter formulas to compute additional health indicators. [[use case](https://github.com/health-reporter/health-reporter/wiki/_Adding-formulas-to-compute-health-indicators)] [[issue](https://github.com/health-reporter/health-reporter/issues/59)]
27. A user shall be able to add new categories to the Tests view. [[issue](https://github.com/BA5S85/health-reporter/issues/53)]
28. A user shall be able to see all the tests that belong under the category that the user has clicked on. [[use case](https://github.com/health-reporter/health-reporter/wiki/_Seeing-tests-after-clicking-on-category.)] [[issue](https://github.com/BA5S85/health-reporter/issues/51)]

## Requirements related to presets

28. A user shall be able to add presets to the system. [[use case](https://github.com/health-reporter/health-reporter/wiki/_Add-new-presets-to-the-system)] [[issue](https://github.com/health-reporter/health-reporter/issues/67)]
29. A user shall be able to add new tests to the preset (update). [[use case](https://github.com/health-reporter/health-reporter/wiki/_Add-new-tests-to-a-preset)] [[issue](https://github.com/health-reporter/health-reporter/issues/68)]
30. A user shall be able to delete presets. [[use case](https://github.com/health-reporter/health-reporter/wiki/_Delete-presets)] [[issue](https://github.com/health-reporter/health-reporter/issues/69)]
31. A user shall be able to view presets. [[use case](https://github.com/health-reporter/health-reporter/wiki/_View-presets)] [[issue](https://github.com/health-reporter/health-reporter/issues/70)]

## Requirements related to the whole system

1. The system's interface must be in English.
2. The colors used should be neutral and conservative.
3. The system must support keyboard and mouse.
4. The system automatically calculates health indicators if user enters formula.  
5. The system should ask confirmation before the delete action.
6. The system should keep records of dates and user names if they are updated.